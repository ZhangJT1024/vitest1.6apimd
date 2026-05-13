# Vi API

Vitest 通过其 `vi` 辅助工具提供实用函数来帮助你。你可以全局访问它（当启用 [globals configuration](/config/#globals) 时），或直接从 `vitest` 导入：

## Mock Modules
本节描述当你 [mocking a module](/guide/mocking#modules) 时可以使用的 API。请注意，Vitest 不支持模拟使用 `require()` 导入的模块。

### vi.mock
- **Type**: `(path: string, factory?: (importOriginal: () => unknown) => unknown) => void`

将来自指定 `path` 的所有导入模块替换为另一个模块。你可以在路径中使用配置的 Vite 别名。对 `vi.mock` 的调用会被提升，因此你在哪里调用它并不重要。它总是在所有导入之前执行。如果你需要引用其作用域之外的变量，你可以在 `vi.hoisted` 中定义它们，并在 `vi.mock` 中引用它们。

> **WARNING**
> vi.mock 仅适用于使用 import 关键字导入的模块。它不适用于 require。
> 为了提升 vi.mock，Vitest 会静态分析你的文件。这意味着不能使用未直接从 vitest 包导入的 vi（例如，从某个工具文件导入的 vi）。请使用从 vitest 导入的 vi 来调用 vi.mock，或启用 globals 配置选项。
> Vitest 不会模拟在 setup 文件中导入的模块，因为它们在测试文件运行时已被缓存。你可以在 `vi.hoisted` 中调用 `vi.resetModules()` 来在运行测试文件之前清除所有模块缓存。

> **WARNING**
> 浏览器模式目前不支持模拟模块。你可以在 GitHub issue 中跟踪此功能。

如果定义了 `factory`，所有导入将返回其结果。Vitest 仅调用一次 factory 并缓存结果以供后续所有导入使用，直到调用 `vi.unmock` 或 `vi.doUnmock`。

与 `jest` 不同，factory 可以是异步的。你可以使用 `vi.importActual` 或一个辅助函数（将 factory 作为第一个参数传入）来获取原始模块。

> **WARNING**
> vi.mock 会被提升（即移）到文件顶部。这意味着无论你在哪里编写它（无论是在 beforeEach 还是 test 内部），它实际上都会在此之前被调用。
> 这也意味着你不能在 factory 内部使用在 factory 外部定义的任何变量。
> 如果你需要在 factory 内部使用变量，请尝试 vi.doMock。它的工作方式相同但不会被提升。请注意它只模拟后续的导入。
> 你还可以引用由 vi.hoisted 方法定义的变量，如果它在 vi.mock 之前声明的话：

> **WARNING**
> 如果你正在模拟一个具有默认导出的模块，你需要在返回的 factory 函数对象中提供一个 default 键。这是 ES 模块特有的注意事项；因此，jest 文档可能有所不同，因为 jest 使用 CommonJS 模块。例如，

如果在你要模拟的文件旁边有一个 `__mocks__` 文件夹，并且没有提供 factory，Vitest 将尝试在 `__mocks__` 子文件夹中找到同名文件并将其用作实际模块。如果你正在模拟一个依赖项，Vitest 将尝试在项目的 [root](/config/#root) 目录（默认为 `process.cwd()`）中找到 `__mocks__` 文件夹。你可以通过 [deps.moduleDirectories](/config/#deps-moduledirectories) 配置选项告诉 Vitest 依赖项的位置。

例如，你有以下文件结构：

如果你在没有提供 factory 的情况下在测试文件中调用 `vi.mock`，它将在 `__mocks__` 文件夹中找到一个文件用作模块：

> **WARNING**
> 请注意，如果你不调用 vi.mock，模块不会被自动模拟。要复制 Jest 的自动模拟行为，你可以在 setupFiles 中为每个需要的模块调用 vi.mock。

如果没有 `__mocks__` 文件夹或提供 factory，Vitest 将导入原始模块并自动模拟其所有导出。有关应用的规则，请参阅 [algorithm](/guide/mocking#automocking-algorithm)。

### vi.doMock
- **Type**: `(path: string, factory?: (importOriginal: () => unknown) => unknown) => void`

与 `vi.mock` 相同，但不会被提升到文件顶部，因此你可以引用全局文件作用域中的变量。模块的下一次 [dynamic import](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import) 将被模拟。

> **WARNING**
> 这不会模拟在此调用之前已导入的模块。不要忘记 ESM 中的所有静态导入总是被提升的，因此将其放在静态导入之前并不会强制它在导入之前被调用：

### vi.mocked
- **Type**: `<T>(obj: T, deep?: boolean) => MaybeMockedDeep<T>`
- **Type**: `<T>(obj: T, options?: { partial?: boolean; deep?: boolean }) => MaybePartiallyMockedDeep<T>`

TypeScript 的类型辅助函数。只是返回传入的对象。

当 `partial` 为 `true` 时，它将期望 `Partial<T>` 作为返回值。默认情况下，这只会让 TypeScript 认为第一层值被模拟了。如果确实如此，你可以传递 `{ deep: true }` 作为第二个参数来告诉 TypeScript 整个对象都被模拟了。

### vi.importActual
- **Type**: `<T>(path: string) => Promise<T>`

导入模块，绕过所有关于是否应该被模拟的检查。如果你想部分模拟模块，这很有用。

### vi.importMock
- **Type**: `<T>(path: string) => Promise<MaybeMockedDeep<T>>`

导入一个模块，其所有属性（包括嵌套属性）都被模拟。遵循与 `vi.mock` 相同的规则。有关应用的规则，请参阅 [algorithm](/guide/mocking#automocking-algorithm)。

### vi.unmock
- **Type**: `(path: string) => void`

从模拟注册表中移除模块。所有导入调用将返回原始模块，即使它之前被模拟过。此调用会被提升到文件顶部，因此它只会取消模拟例如在 `setupFiles` 中定义的模块。

### vi.doUnmock
- **Type**: `(path: string) => void`

与 `vi.unmock` 相同，但不会被提升到文件顶部。模块的下一次导入将导入原始模块而不是模拟。这不会取消模拟先前导入的模块。

### vi.resetModules
- **Type**: `() => Vitest`

通过清除所有模块的缓存来重置模块注册表。这允许模块在重新导入时被重新评估。顶级导入无法重新评估。这对于隔离测试之间本地状态冲突的模块可能很有用。

> **WARNING**
> 不会重置模拟注册表。要清除模拟注册表，请使用 vi.unmock 或 vi.doUnmock。

### vi.dynamicImportSettled
等待所有导入加载完成。如果你有一个同步调用开始导入一个模块，而你又无法以其他方式等待它时，这很有用。

> **TIP**
> 如果在动态导入期间发起了另一个动态导入，此方法将等待所有导入都被解析。
> 此方法还将等待导入解析后的下一个 setTimeout 周期，因此所有同步操作在解析时应该已经完成。

## Mocking Functions and Objects
本节描述如何使用 [method mocks](/api/mock) 以及替换环境和全局变量。

### vi.fn
- **Type:** `(fn?: Function) => Mock`

创建一个函数的间谍，但也可以不传入函数而创建。每次函数被调用时，它都会存储其调用参数、返回值和实例。此外，你可以使用 [methods](/api/mock) 操纵其行为。如果没有提供函数，模拟将在被调用时返回 `undefined`。

### vi.isMockFunction
- **Type:** `(fn: Function) => boolean`

检查给定参数是否为模拟函数。如果你使用 TypeScript，它还会收窄其类型。

### vi.clearAllMocks
将调用所有间谍上的 [.mockClear()](/api/mock#mockclear)。这将清除模拟历史，但不会将其实现重置为默认实现。

### vi.resetAllMocks
将调用所有间谍上的 [.mockReset()](/api/mock#mockreset)。这将清除模拟历史并将其实现重置为空函数（将返回 `undefined`）。

### vi.restoreAllMocks
将调用所有间谍上的 [.mockRestore()](/api/mock#mockrestore)。这将清除模拟历史并将其实现重置为原始实现。

### vi.spyOn
- **Type:** `<T, K extends keyof T>(object: T, method: K, accessType?: 'get' | 'set') => MockInstance`

创建一个对象方法或 getter/setter 的间谍，类似于 `vi.fn()`。它返回一个 [mock function](/api/mock)。

> **TIP**
> 你可以在 afterEach 中调用 vi.restoreAllMocks（或启用 test.restoreMocks）来将所有方法恢复到其原始实现。这将恢复原始对象描述符，因此你将无法更改方法的实现：

### vi.stubEnv 0.26.0+
- **Type:** `(name: string, value: string) => Vitest`

更改 `process.env` 和 `import.meta.env` 上环境变量的值。你可以通过调用 `vi.unstubAllEnvs` 来恢复其值。

> **TIP**
> 你也可以通过直接赋值来更改值，但将无法使用 vi.unstubAllEnvs 来恢复先前的值：

### vi.unstubAllEnvs 0.26.0+
- **Type:** `() => Vitest`

恢复所有通过 `vi.stubEnv` 更改的 `import.meta.env` 和 `process.env` 值。当它第一次被调用时，Vitest 会记住原始值并存储它，直到再次调用 `unstubAllEnvs`。

### vi.stubGlobal
- **Type:** `(name: string | number | symbol, value: unknown) => Vitest`

更改全局变量的值。你可以通过调用 `vi.unstubAllGlobals` 来恢复其原始值。

> **TIP**
> 你也可以通过直接将其赋值给 globalThis 或 window（如果你使用 jsdom 或 happy-dom 环境）来更改值，但将无法使用 vi.unstubAllGlobals 来恢复原始值：

### vi.unstubAllGlobals 0.26.0+
- **Type:** `() => Vitest`

恢复所有通过 `vi.stubGlobal` 更改的 `globalThis`/`global`（以及 `window`/`top`/`self`/`parent`，如果你使用 `jsdom` 或 `happy-dom` 环境）上的全局值。当它第一次被调用时，Vitest 会记住原始值并存储它，直到再次调用 `unstubAllGlobals`。

## Fake Timers
本节描述如何使用 [fake timers](/guide/mocking#timers)。

### vi.advanceTimersByTime
- **Type:** `(ms: number) => Vitest`

此方法将调用每个已启动的定时器，直到达到指定的毫秒数或队列为空——以先到者为准。

### vi.advanceTimersByTimeAsync
- **Type:** `(ms: number) => Promise<Vitest>`

此方法将调用每个已启动的定时器，直到达到指定的毫秒数或队列为空——以先到者为准。这将包括异步设置的定时器。

### vi.advanceTimersToNextTimer
- **Type:** `() => Vitest`

将调用下一个可用的定时器。适用于在每个定时器调用之间进行断言。你可以链式调用它以自行管理定时器。

### vi.advanceTimersToNextTimerAsync
- **Type:** `() => Promise<Vitest>`

将调用下一个可用的定时器，如果它是异步设置的，则等待其解析完成。适用于在每个定时器调用之间进行断言。

### vi.getTimerCount
- **Type:** `() => number`

获取等待中的定时器数量。

### vi.clearAllTimers
移除所有计划运行的定时器。这些定时器将来永远不会运行。

### vi.getMockedSystemTime
- **Type**: `() => Date | null`

返回通过 `setSystemTime` 设置的模拟当前日期。如果日期未被模拟，该方法将返回 `null`。

### vi.getRealSystemTime
- **Type**: `() => number`

当使用 `vi.useFakeTimers` 时，`Date.now` 调用会被模拟。如果你需要获取以毫秒为单位的真实时间，可以调用此函数。

### vi.runAllTicks
- **Type:** `() => Vitest`

调用由 `process.nextTick` 排队的每个微任务。这也将运行所有自行调度的微任务。

### vi.runAllTimers
- **Type:** `() => Vitest`

此方法将调用每个已启动的定时器，直到定时器队列为空。这意味着在 `runAllTimers` 期间调用的每个定时器都将被触发。如果你有一个无限间隔，它将在 10000 次尝试后抛出（可以通过 [fakeTimers.loopLimit](/config/#faketimers-looplimit) 配置）。

### vi.runAllTimersAsync
- **Type:** `() => Promise<Vitest>`

此方法将异步调用每个已启动的定时器，直到定时器队列为空。这意味着在 `runAllTimersAsync` 期间调用的每个定时器（包括异步定时器）都将被触发。如果你有一个无限间隔，它将在 10000 次尝试后抛出（可以通过 [fakeTimers.loopLimit](/config/#faketimers-looplimit) 配置）。

### vi.runOnlyPendingTimers
- **Type:** `() => Vitest`

此方法将调用在 `vi.useFakeTimers` 调用之后启动的每个定时器。它不会触发在其调用期间启动的任何定时器。

### vi.runOnlyPendingTimersAsync
- **Type:** `() => Promise<Vitest>`

此方法将异步调用在 `vi.useFakeTimers` 调用之后启动的每个定时器，包括异步的。它不会触发在其调用期间启动的任何定时器。

### vi.setSystemTime
- **Type**: `(date: string | number | Date) => void`

如果启用了 fake timers，此方法模拟用户更改系统时钟（将影响日期相关 API，如 `hrtime`、`performance.now` 或 `new Date()`）——但是，它不会触发任何定时器。如果未启用 fake timers，此方法将只模拟 `Date.*` 调用。

如果你需要测试依赖于当前日期的任何内容，这很有用——例如代码中的 [Luxon](https://github.com/moment/luxon/) 调用。

### vi.useFakeTimers
- **Type:** `(config?: FakeTimerInstallOpts) => Vitest`

要启用模拟定时器，你需要调用此方法。它将包装所有后续对定时器的调用（例如 `setTimeout`、`setInterval`、`clearTimeout`、`clearInterval`、`setImmediate`、`clearImmediate` 和 `Date`），直到调用 `vi.useRealTimers()`。

当通过 `--pool=forks` 在 `node:child_process` 内运行 Vitest 时，不支持模拟 `nextTick`。NodeJS 在 `node:child_process` 内部使用 `process.nextTick`，模拟它会导致挂起。当使用 `--pool=threads` 运行 Vitest 时，支持模拟 `nextTick`。

该实现内部基于 [@sinonjs/fake-timers](https://github.com/sinonjs/fake-timers)。

> **TIP**
> 从 0.35.0 版本开始，vi.useFakeTimers() 不再自动模拟 process.nextTick。仍然可以通过在 toFake 参数中指定选项来模拟它：vi.useFakeTimers({ toFake: ['nextTick'] })。

### vi.isFakeTimers 0.34.5+
- **Type:** `() => boolean`

如果启用了 fake timers，则返回 `true`。

### vi.useRealTimers
- **Type:** `() => Vitest`

当定时器耗尽时，你可以调用此方法将模拟定时器恢复为其原始实现。所有先前调度的定时器将被丢弃。

## Miscellaneous
Vitest 提供的一组有用的辅助函数。

### vi.waitFor 0.34.5+
- **Type:** `<T>(callback: WaitForCallback<T>, options?: number | WaitForOptions) => Promise<T>`

等待回调成功执行。如果回调抛出错误或返回被拒绝的 promise，它将持续等待，直到成功或超时。

当你需要等待某些异步操作完成时，这非常有用，例如，当你启动一个服务器并需要等待它启动时。

它也适用于异步回调

如果使用了 `vi.useFakeTimers`，`vi.waitFor` 会在每次检查回调中自动调用 `vi.advanceTimersByTime(interval)`。

### vi.waitUntil 0.34.5+
- **Type:** `<T>(callback: WaitUntilCallback<T>, options?: number | WaitUntilOptions) => Promise<T>`

这与 `vi.waitFor` 类似，但如果回调抛出任何错误，执行会立即中断并收到错误消息。如果回调返回假值，下一次检查将继续，直到返回真值。当你需要等待某个东西存在后再进行下一步时，这很有用。

请看下面的示例。我们可以使用 `vi.waitUntil` 来等待元素出现在页面上，然后我们可以对该元素执行某些操作。

### vi.hoisted 0.31.0+
- **Type**: `<T>(factory: () => T) => T`

ES 模块中的所有静态 `import` 语句都会被提升到文件顶部，因此在导入之前定义的任何代码实际上都会在导入评估之后执行。

然而，在导入模块之前调用一些副作用（比如模拟日期）可能会很有用。

为了绕过这个限制，你可以将静态导入重写为动态导入，如下所示：

当运行 `vitest` 时，你可以通过使用 `vi.hoisted` 方法自动完成此操作。

此方法返回从 factory 返回的值。如果你需要方便地访问局部定义的变量，可以在 `vi.mock` factory 中使用该值：

请注意，即使你的环境不支持顶级 await，此方法也可以异步调用：

### vi.setConfig
- **Type**: `RuntimeConfig`

更新当前测试文件的配置。此方法仅支持会影响当前测试文件的配置选项：

### vi.resetConfig
- **Type**: `RuntimeConfig`

如果之前调用了 `vi.setConfig`，这将把配置重置为原始状态。
