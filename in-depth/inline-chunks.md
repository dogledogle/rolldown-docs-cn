# 内联代码块

Rolldown 可以将小型的[公共代码块](./automatic-code-splitting.md#公共代码块)复制到使用它们的文件中。这样，公共代码就会与导入它的文件在同一请求中加载。共享运行时会让这些副本使用相同的模块状态和导出。

## 用法 {#usage}

```js [rolldown.config.mjs]
import { defineConfig } from 'rolldown';

export default defineConfig({
  input: ['src/a.js', 'src/b.js', 'src/c.js'],
  preserveEntrySignatures: false,
  output: {
    dir: 'dist',
    format: 'es',
    codeSplitting: {
      inlineChunks: {
        maxSize: 10 * 1024,
      },
    },
  },
});
```

此示例会内联小于 10 KiB 且符合条件的公共代码块。

[`maxSize`](/reference/TypeAlias.InlineChunksOptions#maxsize) 作用于公共代码块中所有模块大小之和，计算发生在渲染和代码压缩之前。如果 `load` 或 `transform` 钩子为模块返回了 `declaredModuleSize`，Rolldown 会使用该值；否则，Rolldown 会计算转换后源代码的 UTF-8 字节数。默认值 `0` 表示禁用内联；使用 `Infinity` 可以移除大小限制。

::: tip
[配置内联代码块提示词](/prompts/inline-chunks) 会让编码智能体在多个 `maxSize` 值下构建你的项目，并根据测量结果选择一个值。
:::

配置入口、插件生成的入口和手动代码块永远不会被内联。通过 [`import()` 加载](#modules-loaded-with-import)的公共代码块也可以被内联。只要任一模块与 [`exclude`](/reference/TypeAlias.InlineChunksOptions#exclude) 匹配，它所在的整个公共代码块就会被单独保留。

当 `maxSize` 大于 `0` 时，除非满足以下所有条件，否则构建会失败。

- ESM 输出（[`output.format: 'es'`](/reference/OutputOptions.format)）。
- 将 [`preserveEntrySignatures`](/reference/InputOptions.preserveEntrySignatures) 显式设置为 `false`（允许 Rolldown 移除未使用的入口导出），或设置为 `'exports-only'`（保留这些导出）。
- [`output.preserveModules`](/reference/OutputOptions.preserveModules) 和 `experimental.onDemandWrapping` 均关闭。
- 启用 [`strictExecutionOrder`](/reference/OutputOptions.strictExecutionOrder)。

如果未设置 `strictExecutionOrder`，内联会将其开启。在严格执行顺序下，如果静态导入循环到达了包含顶层 `await` 的模块，初始化过程可能会卡住。[#9548](https://github.com/rolldown/rolldown/issues/9548)

::: info 严格执行顺序带来的额外文件
无论是否启用内联，`strictExecutionOrder` 都可能增加文件。当另一个代码块导入某个入口的代码块时，该入口会变成一个小型门面文件，其代码会移入单独的代码块。对于配置入口和插件生成的入口，内联永远不会移除该代码块。Rolldown 运行时也可能有自己的文件。因此，与关闭 `strictExecutionOrder` 相比，构建可能产生更多文件和更多初始请求。Rolldown 团队正在努力减少 `strictExecutionOrder` 产生的这些额外文件。
:::

开启内联时，Rolldown 绝不会将运行时合并到另一个代码块中，即使单独启用 `strictExecutionOrder` 时构建会这样做。

使用 `'exports-only'` 时，如果入口导出了在某个公共代码块中声明的绑定，该公共代码块就会保留自己的文件；因此使用 `false` 可以让 Rolldown 内联更多代码块。React Router 框架模式使用 `'exports-only'`，该模式可与内联配合使用。

## 迁移

将 `output.codeSplitting.experimentalInlineCommonChunks` 重命名为 `output.codeSplitting.inlineChunks`。

如果将这两个名称都设置为对象，Rolldown 会使用整个 `inlineChunks` 对象，并输出以下警告。

> `output.codeSplitting.experimentalInlineCommonChunks` 选项已被忽略，因为已设置 `output.codeSplitting.inlineChunks`。

如果设置了旧选项并将 `inlineChunks` 保留为 `undefined`，Rolldown 会使用旧对象，并输出以下警告。

> `output.codeSplitting.experimentalInlineCommonChunks` 已弃用。请使用 `output.codeSplitting.inlineChunks`。

## 工作原理

自动代码拆分遵循继承自 Rollup 输出模型的两条规则：

1. 模块代码只会出现在一个输出代码块中。
2. 入口只会加载从该入口可到达的应用模块。

[用法](#usage)中的入口 A、B 和 C 都会导入同一个大型库。A 和 B 还会导入一个带计数器的辅助模块：

::: code-group

```js [src/a.js 和 src/b.js]
import './library.js';
import { inc } from './helper.js';

console.log(inc());
```

```js [src/c.js]
import './library.js';
```

```js [src/helper.js]
console.log('helper initialized');
let count = 0;
export function inc() {
  return ++count;
}
```

:::

无论体积如何，库和辅助模块都会进入不同的公共代码块，因为导入它们的入口集合不同。动态导入目标也算作入口，因此惰性路由之间也会出现相同的情况。

[手动代码拆分](./manual-code-splitting.md)可以将它们合并，但这样一来，C 也会加载辅助模块。内联则会把辅助模块复制到 A 和 B 中。假设辅助模块低于 `maxSize`，而库高于该值：

```dot
digraph {
    bgcolor="transparent";
    rankdir=TB;
    node [shape=box, style="filled,rounded", fontname="Arial", fontsize=12, margin="0.2,0.1", color="${#3c3c43|#dfdfd6}", fontcolor="${#3c3c43|#dfdfd6}"];
    edge [color="${#3c3c43|#dfdfd6}"];

    subgraph cluster_before {
        label="独立的公共代码块";
        fontname="Arial";
        fontcolor="${#3c3c43|#dfdfd6}";
        color="${#3c3c43|#dfdfd6}";
        a [label="A", fillcolor="${#fff0e0|#4a2a0a}"];
        b [label="B", fillcolor="${#fff0e0|#4a2a0a}"];
        c [label="C", fillcolor="${#fff0e0|#4a2a0a}"];
        helper [label="辅助模块", fillcolor="${#dcfce7|#14532d}"];
        library [label="库", fillcolor="${#dbeafe|#1e3a5f}"];
        a -> helper;
        b -> helper;
        { a b c } -> library;
    }

    subgraph cluster_after {
        label="辅助模块已内联";
        fontname="Arial";
        fontcolor="${#3c3c43|#dfdfd6}";
        color="${#3c3c43|#dfdfd6}";
        a_inline [label="A + 辅助模块", fillcolor="${#fff0e0|#4a2a0a}"];
        b_inline [label="B + 辅助模块", fillcolor="${#fff0e0|#4a2a0a}"];
        c_inline [label="C", fillcolor="${#fff0e0|#4a2a0a}"];
        library_inline [label="库", fillcolor="${#dbeafe|#1e3a5f}"];
        { a_inline b_inline c_inline } -> library_inline;
    }
}
```

图中省略了共享运行时。

### 在副本之间共享状态

在同一 JavaScript 环境中先加载 A 再加载 B，输出如下：

```text
helper initialized
1
2
```

如果将辅助模块的代码主体粘贴到两个文件中，就会创建两个计数器，而且都从 `0` 开始。每个文件都会输出 `helper initialized` 和 `1`。导出对象和函数的身份也会不同。

Rolldown 会把公共代码块包装在一个*工厂函数*中，并将每个副本注册到共享运行时。A 和 B 都包含以下代码（名称已简化，省略了库导入和入口包装代码）：

<!-- prettier-ignore -->
```js
import {
  __share,
  __share_require,
  __share_export,
  __esmMin,
} from './rolldown-runtime.js';

__share('helper', (exports) => {
  let count;
  function inc() {
    return ++count;
  }
  const init_helper = __esmMin(() => {
    console.log('helper initialized');
    count = 0;
  });
  __share_export(exports, {
    inc: () => inc,
    init_helper: () => init_helper,
  });
});

const helper = __share_require('helper');
helper.init_helper();
console.log((0, helper.inc)());
```

| 运行时辅助函数 | 行为 |
| --- | --- |
| `__share` | 注册一个工厂函数，但不调用它。对于同一标识符，首次注册生效。 |
| `__share_require` | 首次使用时运行工厂函数，并缓存其导出对象。 |
| `__esmMin` | 使模块初始化函数只运行一次。 |
| `__share_export` | 通过 getter 暴露导出，保留实时绑定。 |

A 调用 `init_helper` 会初始化共享的 `count`，`inc()` 返回 `1`。B 获得的是同一组函数，因此它的初始化函数不执行任何操作，而 `inc()` 返回 `2`。

将注册与模块初始化分离，可以让工厂函数在使用方运行之前就可用，而模块顶层代码的执行时机由 `strictExecutionOrder` 控制。

所有副本都必须导入同一个运行时代码块，才能共享状态。

### 加载与缓存

| 加载场景 | 独立的辅助模块代码块 | 将辅助模块内联到 A 和 B |
| --- | --- | --- |
| 冷加载 A | 单独加载辅助模块。 | 在 A 内加载辅助模块。 |
| 随后加载 B | 复用已加载的辅助模块。 | 在 B 内加载另一个副本。 |
| 加载更新后的 A；未更改的辅助模块已缓存 | 复用已缓存的辅助模块。 | 在新版 A 内再次加载辅助模块。 |

为了少一次请求，复制一个小型辅助模块或许是值得的。

使用 `maxSize: Infinity` 时，同样的取舍也适用于由 A、B 和 C 共享的大型库：如果它符合内联条件，加载全部三个入口会传输该库的三份副本。运行时还会增加一个共享文件和额外的执行开销。

多个文件可以包含符合 `maxSize` 的代码块的副本。如果某个代码块在第一份之外的各副本源代码总大小达到 [`maxDuplicatedSize`](/reference/TypeAlias.InlineChunksOptions#maxduplicatedsize)，Rolldown 就会将其单独保留。该限制的默认值为 50 KiB，使用 `Infinity` 可以移除该限制。内联并不保证代码块更少或加载更快。在选择 `maxSize` 和 `maxDuplicatedSize` 之前，请比较内联与不内联时的初始加载及后续导航。

## 优化

### 避免不必要的副本

A 和 B 各需要一个工厂函数，因为任一入口都可能先加载。在下一个示例中，两者都会动态导入 `detail.js`，而该模块也会使用辅助模块。无论哪个导入先开始，A 或 B 都已经注册了工厂函数，因此 `detail.js` 不需要再包含一份副本：

```dot
digraph {
    bgcolor="transparent";
    rankdir=TB;
    node [shape=box, style="filled,rounded", fontname="Arial", fontsize=12, margin="0.2,0.1", color="${#3c3c43|#dfdfd6}", fontcolor="${#3c3c43|#dfdfd6}"];
    edge [fontname="Arial", fontsize=10, color="${#3c3c43|#dfdfd6}", fontcolor="${#3c3c43|#dfdfd6}"];

    a [label="A + 辅助模块工厂函数", fillcolor="${#fff0e0|#4a2a0a}"];
    b [label="B + 辅助模块工厂函数", fillcolor="${#fff0e0|#4a2a0a}"];
    detail [label="detail.js\n使用已注册的工厂函数", fillcolor="${#dcfce7|#14532d}"];
    { rank=same; a; b; }
    a -> detail [label="import()"];
    b -> detail [label="import()"];
}
```

```js [detail.js]
import { __share_require } from './rolldown-runtime.js';

const helper = __share_require('helper');
helper.init_helper();
console.log((0, helper.inc)());
```

Rolldown 只有在来自配置入口或插件生成入口的每条已知路径都先提供该工厂函数时，才会省略副本。更早的静态依赖也可以提供该工厂函数。

### 使用 `import()` 加载的模块 {#modules-loaded-with-import}

一个模块可以由一个入口静态导入，而另一个入口通过 `import()` 加载：

::: code-group

```js [src/a.js]
import { inc } from './helper.js';

console.log(inc());
```

```js [src/d.js]
button.onclick = () => import('./helper.js').then((helper) => helper.inc());
```

:::

辅助模块的代码会进入一个由 A 和该 `import()` 共同加载的公共代码块。当该公共代码块被内联后，A 会包含一份辅助模块的代码副本，而 `import()` 会加载一个负责注册该辅助模块且不导出任何内容的文件。随后，调用点会从共享运行时读取辅助模块（名称已简化）：

```js [d.js]
import { __share_require } from './rolldown-runtime.js';

button.onclick = () =>
  import('./helper.js')
    .then((n) => ((n = __share_require('helper')), n.init_helper(), n.helper_namespace))
    .then((helper) => helper.inc());
```

无论哪份副本先注册，所有调用方都会使用这一份，因此辅助模块只会运行一次，其命名空间对象也会共享。A 不会请求该辅助模块的文件；即使 A 已经注册了该辅助模块，D 也只会在 `import()` 运行时请求它。如果每个调用该 `import()` 的文件都已注册该辅助模块，Rolldown 就不会为它生成文件。

这适用于 `import()` 目标可以合并到公共代码块的情况。如果目标同时也是配置入口或插件生成的入口，它会保留自己的文件。如果任何被打包的模块使用了顶层 `await`，每个被打包的 `import()` 目标都会保留自己的文件。如果目标的代码位于公共代码块中，目标文件会重新导出它的绑定。这种重新导出会使该公共代码块保持独立。

### 让模块保持在同一作用域

Rolldown 会将整个公共代码块包装在一个工厂函数中，因此其中的模块可以直接相互引用。代码压缩器可以在该作用域内重命名和内联代码。从工厂函数外部发起的引用会经过其导出对象，从而限制跨边界的优化。

## 兼容性

### 代码块选择

即使低于 `maxSize`，公共代码块在以下情况下也不会被内联：

- 包含顶层 await，或静态依赖于包含顶层 await 的模块。
- 包含 `import.defer()` 调用的目标。
- 包含经无用代码消除后仍然存在的 `import.meta`，但 `import.meta.ROLLDOWN_FILE_URL_referenceId` 除外。
- 包含无法解析的动态导入，或导入了外部模块。
- 另一个输出代码块重新导出了它的某个绑定。
- 包含声明模块或内置的 `asset` 或 `copy` 模块。

直接使用 `eval`，或涉及未内联代码块的静态循环，也可能导致无法内联。

急切入口和使用静态 `import defer` 的入口可以共享一个内联模块。该模块只会执行一次，执行时机为急切入口加载时或延迟入口首次读取导出时，以先发生者为准。

### 插件

- 被内联的模块会出现在每个包含其副本的代码块的 [`moduleIds`](/reference/Interface.RenderedChunk#moduleids) 和 [`modules`](/reference/Interface.RenderedChunk#modules) 中。CSS 提取插件和 SSR manifest 插件必须考虑模块属于多个代码块的情况。

  ::: tip Vite
  对于应用构建，Vite 默认启用 `build.cssCodeSplit`。
  启用 CSS 拆分后，Vite 会把内联公共代码块的 CSS 放入每个包含其代码的代码块的样式中。
  这些副本会取代公共代码块自身的样式表。
  Vite 8.4.1 及更高版本会将这部分 CSS 计入 `maxSize`。

  请确保你的样式不依赖于规则顺序。
  共享规则的后一份副本可能会覆盖较早样式表中优先级相同的规则。
  对于任何应当覆盖共享样式的规则，请使用更具体的选择器。

  如果你的样式依赖于规则顺序，请在 `inlineChunks` 中使用 `exclude`，将包含样式的公共代码块单独保留。
  请匹配 Vite 处理的所有样式扩展名，包括预处理器文件。

  ```js
  exclude: /\.(css|scss|sass|less|styl|stylus|pcss|postcss|sss)(\?|$)/,
  ```

  :::

- Rolldown 会为每个副本调用一次 [`resolveFileUrl`](/reference/Interface.Plugin#resolvefileurl)，并传入该副本所在代码块的 `chunkId` 和 `relativePath`。

- 如果 `renderChunk` 或 `resolveFileUrl` 钩子为各副本提供了不同的值，则首次注册的副本会决定所有使用方得到的值。请对受影响的模块使用 [`exclude`](/reference/TypeAlias.InlineChunksOptions#exclude)。

更多背景信息，请参阅[设计 RFC](https://github.com/rolldown/rolldown/discussions/10693)。欢迎在[反馈 issue](https://github.com/rolldown/rolldown/issues/11040)中分享应用结果并报告缺陷。
