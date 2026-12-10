# 源阶段导入

[源阶段导入](https://github.com/tc39/proposal-source-phase-imports)可以导入模块的*源代码*而不执行它。对于 WebAssembly 文件，源是编译后的 [`WebAssembly.Module`](https://developer.mozilla.org/en-US/docs/WebAssembly/Reference/JavaScript_interface/Module)，你可以按需实例化任意多次，并传入任意导入：

```js
import source addModule from './add.wasm';

const { exports } = await WebAssembly.instantiate(addModule, {/* imports */});
console.log(exports.add(1, 2));

// The dynamic form returns a promise for the source.
const lazyModule = await import.source('./lazy.wasm');
```

这是跨 Node.js、浏览器和 Cloudflare Workers 加载 WebAssembly 的标准方式，可替代 `?init` 等工具特定的导入方式。

Rolldown 支持[外部模块](./external-modules.md)的源阶段导入，这类导入会保持原样。对于任何其他模块的源阶段导入，Rolldown 会像处理 [JavaScript 模块](#javascript-modules)那样报告 `NON_EXTERNAL_SOURCE_PHASE_IMPORT`。

## 外部模块 {#external-modules}

[外部模块](./external-modules.md)的源阶段导入会保留在输出中：

```js
// input, with `external: ['wasm-pkg/add.wasm']`
import source addModule from 'wasm-pkg/add.wasm';
const load = () => import.source('wasm-pkg/add.wasm');

// output
import source addModule from 'wasm-pkg/add.wasm';
const load = () => import.source('wasm-pkg/add.wasm');
```

静态形式需要 `esm` 输出格式，因为其他格式无法表达它。否则 Rolldown 会报告 `SOURCE_PHASE_FORMAT_UNSUPPORTED` 错误。`import.source()` 是一个表达式，因此会在所有格式中保留。

源阶段导入永远不会执行外部模块。即使源未被使用，Rolldown 也不会为它添加 `import 'wasm-pkg/add.wasm'` 语句。未使用的外部模块源阶段导入会保留为 `import source`，就像 Rollup 为它保留 `import 'ext'` 一样。只有当外部模块没有副作用（例如使用 [`treeshake.moduleSideEffects: false`](/reference/InputOptions.treeshake#modulesideeffects)）且启用了无用代码消除时，它才会被移除。

外部模块的导入属性会像它的其他导入一样保留，即使没有启用 [`experimental.importAttributes`](/reference/InputOptions.experimental#importattributes) 也是如此：保留在 `import source` 的 `with` 子句中，以及 `import.source()` 的选项中（`import.source('ext', { with: { type: 'wasm' } })`）。该提案的 ECMA-262 文本允许这两种形式，但该文本尚未合并，并且 Node.js 24 和 26 无法解析它们。

## JavaScript 模块 {#javascript-modules}

JavaScript 模块没有源表示形式，因此规范规定对它的源阶段导入会以 `SyntaxError` 失败。Rolldown 遵循这一点：

- 静态 `import source x from './dep.js'` 会导致整个模块图链接失败，因此 Rolldown 会在构建时报告 `NON_EXTERNAL_SOURCE_PHASE_IMPORT` 错误。
- `import.source('./dep.js')` 只会在运行时失败，并且该失败可以被捕获。Rolldown 会报告 `NON_EXTERNAL_SOURCE_PHASE_IMPORT` 警告，并将该调用替换为 `Promise.reject(new SyntaxError(...))`，因此运行时行为与未打包时相同。
