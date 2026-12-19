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

Rolldown 支持以下源阶段导入：

- **属于打包范围的 WebAssembly 文件**（`.wasm`）。
- **外部模块**，这类导入会保持原样。

## WebAssembly 文件 {#webassembly-files}

以源阶段导入 `.wasm` 文件时，Rolldown 会将该文件作为资源输出（命名使用 [`output.assetFileNames`](/reference/OutputOptions.assetFileNames)），并生成用于提供 `WebAssembly.Module` 的代码。生成代码获取该模块的方式取决于目标运行时支持的功能，并由 [`experimental.wasmSourcePhase`](/reference/InputOptions.experimental#wasmsourcephase) 控制：

| 值               | 输出                                                                                     | 适用场景                                                                                                    |
| ---------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `preserve`       | `import source addModule from './assets/add-[hash].wasm'`                                | 原生支持源阶段导入的运行时，例如较新的 Node.js 版本和 Cloudflare Workers（`import.source()` 要求兼容性日期为 `2026-11-17` 或更晚） |
| `default-import` | `import addModule from './assets/add-[hash].wasm'`                                       | 仅支持以默认导入方式加载 `.wasm` 文件的运行时和工具                                                         |
| `fetch`          | `fetch(url)`（使用 `WebAssembly.compileStreaming`，必要时回退到 `WebAssembly.compile`）  | 浏览器                                                                                                      |
| `fs`             | `new WebAssembly.Module(readFileSync(url), compileOptions)` with `node:fs`               | 不具备原生支持的 Node.js 版本                                                                               |

`fetch` 和 `fs` 都会将 `{ builtins: ['js-string'], importedStringConstants: 'wasm:js/string-constants' }` 作为编译选项传入，以启用 [JS 字符串内置功能](https://github.com/WebAssembly/js-string-builtins)和导入的字符串常量，从而与原生 `import source` 的行为一致。不支持编译选项的运行时会忽略这个额外参数。

默认值取决于 [`platform`](/reference/InputOptions.platform)：`browser` 使用 `fetch`，`node` 使用 `fs`，`neutral` 使用 `preserve`。

::: tip 为 Node.js 构建
除 `cjs` 外，所有输出格式的 `platform` 默认值都是 `browser`。因此，`esm` 构建会采用 `fetch` 策略，而其输出在 Node.js 上会失败，因为 Node.js 无法 `fetch` 一个 `file:` URL。若要让 `esm` 构建在 Node.js 上运行，请设置 `platform: 'node'`，或自行设置 `experimental.wasmSourcePhase`。
:::

```js
// rolldown.config.js
export default {
  input: 'src/index.js',
  platform: 'node',
  experimental: {
    // The target Node.js version can load `import source` natively.
    wasmSourcePhase: 'preserve',
  },
};
```

需要注意以下几点：

- 在 `esm` 输出格式之外，`fetch` 无法工作，因为它使用了顶层 await。`preserve` 和 `default-import` 也无法工作，因为它们需要 `import` 声明。对于这些组合，Rolldown 会报告 `SOURCE_PHASE_FORMAT_UNSUPPORTED` 错误。自行加载源的[插件](#plugins)不受这些限制。
- `fs` 可用于所有输出格式，但其默认的[文件 URL](/apis/plugin-api/file-urls) 需要 `import.meta.url`，而 Rolldown 只能在面向 Node.js 的 CommonJS 输出中替换它。在其他格式中，请通过 [`resolveFileUrl`](/reference/Interface.Plugin#resolvefileurl) 钩子提供 URL。若没有此类钩子，Rolldown 会发出 `EMPTY_IMPORT_META` 警告，且输出会在运行时失败。
- 当运行时支持 `WebAssembly.compileStreaming` 且服务器以 `application/wasm` MIME 类型提供 `.wasm` 文件时，`fetch` 会使用 `WebAssembly.compileStreaming`；否则，它会回退到 `response.arrayBuffer()` 和 `WebAssembly.compile`。仍建议以 `Content-Type: application/wasm` 提供 `.wasm` 文件，以便浏览器在下载的同时进行编译。
- 对被打包文件进行源阶段导入不会产生副作用。如果没有代码读取导入的源，Rolldown 会移除生成的代码，即使[插件](#plugins)在没有设置 `moduleSideEffects: false` 的情况下加载了源也是如此。`.wasm` 资源仍会被输出。使用 `treeshake: false` 时，未使用的源阶段导入会保留，裸 `import.source()` 调用也会保留。
- Rolldown 会检查每个被打包的 `.wasm` 文件是否以 WebAssembly 模块的头部开始：魔数 `\0asm` 和版本 1。头部错误会导致构建错误，即使无用代码消除移除了该导入也是如此，因为原生源阶段导入会在任何模块运行之前编译该文件。Rolldown 不会验证文件其余部分，因此，一个头部正确但正文损坏的未使用文件不会报错。自行加载源的[插件](#plugins)会跳过此检查。
- 同一文件的源阶段导入和常规导入是不同模块。在内部，承载源代码的模块 id 为 `<path>?phase=source`。启用 [`experimental.importAttributes`](/reference/InputOptions.experimental#importattributes) 时，属性会排在其后（`<path>?phase=source&attributes=...`）。有关插件能获取哪些信息，请参阅[插件](#plugins)。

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

## 插件 {#plugins}

与 Rollup 一样，`resolveId` 和 `resolveDynamicImport` 钩子不会接收导入的阶段。同一说明符的源阶段导入和常规导入会解析为相同的 id。如果该 id 是打包范围内的 `.wasm` 文件，源阶段导入随后会进入一个 id 为 `<path>?phase=source` 的独立模块。

插件查看模块阶段的方式与查看[导入属性](./import-attributes.md)的方式相同：

- `load` 和 `transform` 钩子对于承载源代码的模块会收到 `phase: 'source'`，对于其他模块会收到 `phase: 'evaluation'`（位于 `load` 的选项中，以及 `transform` 的 `meta` 中）。它们的 `rawId` 是不含 `?phase=source` 的路径，因此请从该路径读取文件。
- 当导入方是这样的模块时，`resolveId` 和 `resolveDynamicImport` 钩子会收到 `importerPhase: 'source'`，对于其他导入方则会收到 `importerPhase: 'evaluation'`。它们的 `importerRawId` 是不含 `?phase=source` 的路径。
- `this.load({ id: { rawId, phase: 'source' } })` 会加载 `rawId` 中承载源代码的模块，而 `this.resolve(source, { rawId, phase: 'source' })` 会从该模块进行解析。
- 来自 `rolldown/utils` 的 `stringifyModuleId(rawId, attributes, phase)` 和 `parseModuleId(id)` 用于构建和拆分 id。

::: warning 避免使用 `?phase=source`
只有 Rolldown 会设置阶段。你在说明符中写入或从 `resolveId` 返回的 `?phase=source` 查询只是一个普通查询：`import x from './a.wasm?phase=source'` 不会导入源。
:::

要以自己的方式加载 `.wasm` 文件的源，请使用 `load` 钩子：

```js
export default {
  name: 'load-wasm-source',
  load(id, { rawId, phase }) {
    if (phase === 'source' && rawId.endsWith('.wasm')) {
      // The generated module must have a `default` export that is the source.
      return `export default await loadWasmModule(${JSON.stringify(rawId)});`;
    }
  },
};
```

内置加载器在用户插件之后运行，因此你的插件也可以支持内置策略不支持的输出格式。

内置加载器会从磁盘读取 `rawId` 对应的文件。对于 `\0foo.wasm` 这样的虚拟模块，你的插件还必须在 `phase` 为 `'source'` 时加载该模块。否则，构建会以 `UNLOADABLE_DEPENDENCY` 失败。
