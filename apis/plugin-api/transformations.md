# 源代码转换

如果插件转换了源代码，就应该自动生成 source map，除非插件提供了明确的 `sourceMap: false` 选项。对于只有一个源的 source map，Rolldown 只需要 `mappings` 属性：该源就是模块本身，因此 Rolldown 会用模块 ID 为它命名，并用钩子接收到的代码填充缺失或为空的 `sourcesContent`。[magic-string](https://github.com/Rich-Harris/magic-string) 提供了一种简单的方法，可为添加或删除代码片段等基础转换生成此类映射。

包含多个源的 source map 会保留自己的 `sources` 和 `sourcesContent`，包括值为 `''` 和 `null` 的条目。Rolldown 只会为指向该模块的源填充缺失、为 `null` 或为空的内容。如果某个源就是模块 ID，或者是一个在二者都经过规范化后与模块 ID 相等的绝对路径，则该源指向该模块。如果某个相对路径能基于模块所在目录和 `sourceRoot` 解析为规范化后的模块 ID，则该源也指向该模块。

如果生成 source map 没有意义，请返回一个空的 source map：

```js
return {
  code: transformedCode,
  map: { mappings: '' },
};
```

此时没有任何输出映射会指向模块先前的代码，因此输出 sourcemap 会将这部分代码从 `sources`、`sourcesContent` 和 `names` 中排除。

如果转换没有移动代码，可以返回 `null` 来保留现有 source map：

```js
return {
  code: transformedCode,
  map: null,
};
```

## 修改 AST

如需修改 AST 并将其转回代码，请使用 [`esrap`](https://npmx.dev/package/esrap) 之类的 AST 打印器。Rolldown 本身不包含这类工具。

例如，以下插件会从 `.ts` 和 `.tsx` 文件中移除 `debugger` 语句：

```js
import { print } from 'esrap';
import tsx from 'esrap/languages/tsx';
import { walk } from 'oxc-walker';
import { parseSync } from 'rolldown/utils';

export default function removeDebugger() {
  return {
    name: 'remove-debugger',
    transform: {
      filter: { id: /\.tsx?$/, code: 'debugger' },
      handler(code, id) {
        // 与 `this.parse` 不同，`parseSync` 还会返回注释。
        const { program, comments, errors } = parseSync(id, code);
        // 保持代码原样，以便 Rolldown 报告语法错误。
        if (errors.length > 0) return;

        // AST 只包含偏移量。esrap 需要行号和列号来处理注释和 source map。
        const lines = code.split('\n');
        const positions = lines.flatMap((text, i) =>
          Array.from({ length: text.length + 1 }, (_, column) => ({ line: i + 1, column })),
        );

        walk(program, {
          enter(node) {
            const loc = { start: positions[node.start], end: positions[node.end] };
            Object.assign(node, { loc });
            if (node.type === 'DebuggerStatement') {
              this.replace({ ...node, type: 'EmptyStatement' });
            }
          },
        });

        const commentsWithLoc = comments.map((comment) => ({
          ...comment,
          loc: { start: positions[comment.start], end: positions[comment.end] },
        }));
        return print(program, tsx({ comments: commentsWithLoc }));
      },
    },
  };
}
```

`esrap` 不会输出 `#!` 行，因此此示例会将其移除。

## 转换代码块

可以使用 [`renderChunk`](https://rolldown.rs/reference/Interface.Plugin#renderchunk) 转换代码块。如果返回所应用转换的 sourcemap，Rolldown 会将该映射与之前的转换组合起来，并根据选项重新构建 `x_google_ignoreList` 字段：

```js
import MagicString from 'magic-string';

export default function myPlugin() {
  return {
    name: 'example',
    renderChunk(code) {
      const s = new MagicString(code);
      s.prepend('/* banner */\n');
      return { code: s.toString(), map: s.generateMap({ hires: 'boundary' }) };
    },
  };
}
```

我们不建议在 [`generateBundle`](https://rolldown.rs/reference/Interface.Plugin#generatebundle) 中进行转换。它在哈希计算之后运行，因此输出文件名保留的是未转换代码的哈希；同时它在 `.map` 资源构建之后运行，因此编辑 `chunk.map` 不会改变该文件。不过，如果必须在那里转换，请组合映射并自行写入资源：

```js
import remapping from '@jridgewell/remapping';
import MagicString from 'magic-string';

export default function myPlugin() {
  return {
    name: 'example',
    generateBundle(options, bundle) {
      for (const chunk of Object.values(bundle)) {
        if (chunk.type !== 'chunk') continue;

        const s = new MagicString(chunk.code);
        // ……你的转换逻辑……
        if (!s.hasChanged()) continue;

        // 低分辨率映射在组合时可能退化为空，因此请保留边界处的映射。
        const step = s.generateMap({ source: chunk.fileName, hires: 'boundary' });
        chunk.code = s.toString();

        if (chunk.map) {
          // 组合 source map
          chunk.map = remapping([step, chunk.map], () => null);

          // 输出文件来自此资源，而不是来自 `chunk.map`。
          const asset = bundle[`${chunk.fileName}.map`];
          if (asset) asset.source = chunk.map.toString();
        }
      }
    },
  };
}
```
