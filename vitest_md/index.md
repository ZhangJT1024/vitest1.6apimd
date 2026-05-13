# 测试 API 参考（索引）

以下类型用于下面的类型签名中

Vitest 1.3.0 弃用了将选项作为最后一个参数的用法。在 2.0.0 版本移除该语法之前，您将看到弃用警告。如果您需要传递选项，请使用 `test` 函数的第二个参数：

当测试函数返回一个 promise 时，运行器将等待其 resolve 后再收集异步断言。如果 promise 被 reject，则测试将失败。

> **提示**
> 在 Jest 中，TestFunction 也可以是类型 (done: DoneCallback) => void。如果使用这种形式，测试将在调用 done 之前不会结束。您可以使用异步函数实现相同的效果，请参阅迁移指南的 Done Callback 部分。

从 Vitest 1.3.0 开始，大多数选项同时支持点语法和对象语法，您可以使用任意喜欢的风格。

## test
- **别名：** `it`

`test` 定义一组相关的断言。它接收测试名称和一个包含待测断言的函数。

可选地，您可以提供一个超时时间（以毫秒为单位），用于指定终止前等待的时间。默认值为 5 秒，可以通过 [testTimeout](/config/#testtimeout) 全局配置。

### test.extend 0.32.3+
- **别名：** `it.extend`

使用 `test.extend` 通过自定义 fixtures 扩展测试上下文。这将返回一个新的 `test`，它也是可扩展的，因此您可以根据需要组合更多 fixtures 或覆盖现有的 fixtures。有关更多信息，请参阅[扩展测试上下文](/guide/test-context#test-extend)。

### test.skip
- **别名：** `it.skip`

如果您想跳过某些测试，但由于某种原因不想删除代码，可以使用 `test.skip` 来避免运行它们。

您也可以通过在其[上下文](/guide/test-context)上动态调用 `skip` 来跳过测试：

### test.skipIf
- **别名：** `it.skipIf`

在某些情况下，您可能在不同的环境中多次运行测试，而某些测试可能与环境相关。您无需使用 `if` 包装测试代码，而是可以使用 `test.skipIf` 在条件为真时跳过测试。

> **警告**
> 当将 Vitest 用作类型检查器时，您不能使用此语法。

### test.runIf
- **别名：** `it.runIf`

与 `test.skipIf` 相反。

> **警告**
> 当将 Vitest 用作类型检查器时，您不能使用此语法。

### test.only
- **别名：** `it.only`

使用 `test.only` 仅在给定套件中运行某些测试。这在调试时很有用。

可选地，您可以提供一个超时时间（以毫秒为单位），用于指定终止前等待的时间。默认值为 5 秒，可以通过 [testTimeout](/config/#testtimeout) 全局配置。

有时，仅运行某个文件中的 `only` 测试非常有用，忽略整个测试套件中所有其他会污染输出的测试。

为此，请使用包含相关测试的特定文件运行 `vitest`。

### test.concurrent
- **别名：** `it.concurrent`

`test.concurrent` 将连续的测试标记为并行运行。它接收测试名称、包含待收集测试的异步函数以及可选的超时时间（以毫秒为单位）。

`test.skip`、`test.only` 和 `test.todo` 可以与并发测试一起使用。以下所有组合都是有效的：

运行并发测试时，快照和断言必须使用本地[测试上下文](/guide/test-context)中的 `expect`，以确保检测到正确的测试。

> **警告**
> 当将 Vitest 用作类型检查器时，您不能使用此语法。

### test.sequential
- **别名：** `it.sequential`

`test.sequential` 将测试标记为顺序执行。如果您想在 `describe.concurrent` 或使用 `--sequence.concurrent` 命令选项时按顺序运行测试，这将非常有用。

### test.todo
- **别名：** `it.todo`

使用 `test.todo` 存根待实现的测试。报告中会显示这些测试的条目，以便您了解还有多少测试需要实现。

### test.fails
- **别名：** `it.fails`

使用 `test.fails` 指示断言将显式失败。

> **警告**
> 当将 Vitest 用作类型检查器时，您不能使用此语法。

### test.each
- **别名：** `it.each`

当您需要使用不同变量运行相同测试时，请使用 `test.each`。您可以按照测试函数参数的顺序，使用 [printf 格式化](https://nodejs.org/api/util.html#util_util_format_format_args) 在测试名称中注入参数。

- `%s`：字符串
- `%d`：数字
- `%i`：整数
- `%f`：浮点数
- `%j`：json
- `%o`：对象
- `%#`：测试用例的索引
- `%%`：百分号（'%'）

如果您使用对象作为参数，还可以使用 `$` 前缀访问对象属性：

如果您使用对象作为参数，还可以使用 `.` 访问对象属性：

从 Vitest 0.25.3 开始，您还可以使用模板字符串表格。

- 第一行应为列名，用 `|` 分隔；
- 后续一行或多行数据使用 `${value}` 语法作为模板字面量表达式提供。

如果您想访问 `TestContext`，请使用带有单个测试的 `describe.each`。

> **提示**
> Vitest 使用 Chai 的 format 方法处理 $values。如果值被截断过多，您可以在配置文件中增加 chaiConfig.truncateThreshold。

> **警告**
> 当将 Vitest 用作类型检查器时，您不能使用此语法。

## bench
- **类型：** `(name: string | Function, fn: BenchFunction, options?: BenchOptions) => void`

`bench` 定义一个基准测试。在 Vitest 中，基准测试是一个定义一系列操作的函数。Vitest 多次运行此函数以显示不同的性能结果。

Vitest 底层使用 [tinybench](https://github.com/tinylibs/tinybench) 库，继承了其所有选项，这些选项可用作第三个参数。

### bench.skip
- **类型：** `(name: string | Function, fn: BenchFunction, options?: BenchOptions) => void`

您可以使用 `bench.skip` 语法跳过运行某些基准测试。

### bench.only
- **类型：** `(name: string | Function, fn: BenchFunction, options?: BenchOptions) => void`

使用 `bench.only` 仅在给定套件中运行某些基准测试。这在调试时很有用。

### bench.todo
- **类型：** `(name: string | Function) => void`

使用 `bench.todo` 存根待实现的基准测试。

## describe
当您在文件顶层使用 `test` 或 `bench` 时，它们会被收集为隐式套件的一部分。使用 `describe`，您可以在当前上下文中定义一个新的套件，作为一组相关的测试或基准测试以及其他嵌套套件。套件让您可以组织测试和基准测试，使报告更加清晰。

如果您有层次结构的测试或基准测试，还可以嵌套 describe 块：

### describe.skip
- **别名：** `suite.skip`

在套件中使用 `describe.skip` 以避免运行特定的 describe 块。

### describe.skipIf
- **别名：** `suite.skipIf`

在某些情况下，您可能在不同的环境中多次运行套件，而某些套件可能与环境相关。您无需使用 `if` 包装套件，而是可以使用 `describe.skipIf` 在条件为真时跳过套件。

> **警告**
> 当将 Vitest 用作类型检查器时，您不能使用此语法。

### describe.runIf
- **别名：** `suite.runIf`

与 `describe.skipIf` 相反。

> **警告**
> 当将 Vitest 用作类型检查器时，您不能使用此语法。

### describe.only
- **类型：** `(name: string | Function, fn: TestFunction, options?: number | TestOptions) => void`

使用 `describe.only` 仅运行某些套件

有时，仅运行某个文件中的 `only` 测试非常有用，忽略整个测试套件中所有其他会污染输出的测试。

为此，请使用包含相关测试的特定文件运行 `vitest`。

### describe.concurrent
- **别名：** `suite.concurrent`

套件中的 `describe.concurrent` 将所有测试标记为并发。

`.skip`、`.only` 和 `.todo` 可以与并发套件一起使用。以下所有组合都是有效的：

运行并发测试时，快照和断言必须使用本地[测试上下文](/guide/test-context)中的 `expect`，以确保检测到正确的测试。

> **警告**
> 当将 Vitest 用作类型检查器时，您不能使用此语法。

### describe.sequential
- **别名：** `suite.sequential`

套件中的 `describe.sequential` 将所有测试标记为顺序执行。如果您想在 `describe.concurrent` 或使用 `--sequence.concurrent` 命令选项时按顺序运行测试，这将非常有用。

### describe.shuffle
- **别名：** `suite.shuffle`

Vitest 提供了通过 CLI 标志 [--sequence.shuffle](/guide/cli) 或配置选项 [sequence.shuffle](/config/#sequence-shuffle) 以随机顺序运行所有测试的方式，但如果您只想让部分测试套件以随机顺序运行测试，可以使用此标志进行标记。

`.skip`、`.only` 和 `.todo` 可以与随机套件一起使用。

> **警告**
> 当将 Vitest 用作类型检查器时，您不能使用此语法。

### describe.todo
- **别名：** `suite.todo`

使用 `describe.todo` 存根待实现的套件。报告中会显示这些测试的条目，以便您了解还有多少测试需要实现。

### describe.each
- **别名：** `suite.each`

如果您有多个依赖相同数据的测试，请使用 `describe.each`。

从 Vitest 0.25.3 开始，您还可以使用模板字符串表格。

- 第一行应为列名，用 `|` 分隔；
- 后续一行或多行数据使用 `${value}` 语法作为模板字面量表达式提供。

> **警告**
> 当将 Vitest 用作类型检查器时，您不能使用此语法。

## 设置与拆卸
这些函数允许您钩入测试的生命周期，以避免重复的设置和拆卸代码。它们适用于当前上下文：如果在顶层使用，则作用于文件；如果在 `describe` 块内，则作用于当前套件。当您将 Vitest 用作类型检查器时，不会调用这些钩子。

### beforeEach
- **类型：** `beforeEach(fn: () => Awaitable<void>, timeout?: number)`

注册一个回调函数，在当前上下文中的每个测试运行之前调用。如果该函数返回一个 promise，Vitest 会等待 promise resolve 后再运行测试。

可选地，您可以传递一个超时时间（以毫秒为单位），定义终止前等待的时间。默认值为 5 秒。

这里，`beforeEach` 确保为每个测试添加用户。

从 Vitest v0.10.0 开始，`beforeEach` 还接受一个可选的清理函数（等同于 `afterEach`）。

### afterEach
- **类型：** `afterEach(fn: () => Awaitable<void>, timeout?: number)`

注册一个回调函数，在当前上下文中的每个测试完成后调用。如果该函数返回一个 promise，Vitest 会等待 promise resolve 后再继续。

可选地，您可以提供一个超时时间（以毫秒为单位），用于指定终止前等待的时间。默认值为 5 秒。

这里，`afterEach` 确保每个测试运行后清除测试数据。

> **提示**
> Vitest 1.3.0 添加了 onTestFinished 钩子。您可以在测试执行期间调用它，以在测试运行完成后清理任何状态。

### beforeAll
- **类型：** `beforeAll(fn: () => Awaitable<void>, timeout?: number)`

注册一个回调函数，在开始运行当前上下文中的所有测试之前调用一次。如果该函数返回一个 promise，Vitest 会等待 promise resolve 后再运行测试。

可选地，您可以提供一个超时时间（以毫秒为单位），用于指定终止前等待的时间。默认值为 5 秒。

这里，`beforeAll` 确保在测试运行之前设置模拟数据。

从 Vitest v0.10.0 开始，`beforeAll` 还接受一个可选的清理函数（等同于 `afterAll`）。

### afterAll
- **类型：** `afterAll(fn: () => Awaitable<void>, timeout?: number)`

注册一个回调函数，在当前上下文中的所有测试运行完成之后调用一次。如果该函数返回一个 promise，Vitest 会等待 promise resolve 后再继续。

可选地，您可以提供一个超时时间（以毫秒为单位），用于指定终止前等待的时间。默认值为 5 秒。

这里，`afterAll` 确保在所有测试运行后调用 `stopMocking` 方法。

## 测试钩子
Vitest 提供了一些钩子，您可以在测试执行*期间*调用它们，以在测试运行完成后清理状态。

> **警告**
> 如果在测试体外部调用这些钩子，它们将抛出错误。

### onTestFinished 1.3.0+
此钩子总是在测试运行完成后被调用。它在 `afterEach` 钩子之后被调用，因为它们可能影响测试结果。它接收一个包含当前测试结果的 `TaskResult` 对象。

> **警告**
> 如果您正在并发运行测试，应始终使用测试上下文中的 onTestFinished 钩子，因为 Vitest 不会在全局钩子中跟踪并发测试：

此钩子在创建可重用逻辑时特别有用：

> **提示**
> 此钩子始终以相反顺序调用，不受 sequence.hooks 选项影响。

### onTestFailed
此钩子仅在测试失败后被调用。它在 `afterEach` 钩子之后被调用，因为它们可能影响测试结果。它接收一个包含当前测试结果的 `TaskResult` 对象。此钩子对于调试很有用。

> **警告**
> 如果您正在并发运行测试，应始终使用测试上下文中的 onTestFailed 钩子，因为 Vitest 不会在全局钩子中跟踪并发测试：
