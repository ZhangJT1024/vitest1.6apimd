# Expect API

以下类型用于下面的类型签名中

`expect` 用于创建断言。在此上下文中，`assertions` 是可以调用的函数，用于断言某个语句。Vitest 默认提供 `chai` 断言，以及基于 `chai` 构建的与 `Jest` 兼容的断言。

例如，以下代码断言 `input` 的值等于 `2`。如果不相等，断言将抛出一个错误，测试将失败。

从技术上讲，此示例未使用 [test](/api/#test) 函数，因此在控制台中您将看到 Node.js 错误而不是 Vitest 输出。要了解更多关于 `test` 的信息，请阅读 [Test API Reference](/api/)。

此外，`expect` 也可以静态使用，以访问后续描述的匹配器函数等。

> **WARNING**
> 如果表达式没有类型错误，expect 对测试类型没有影响。如果您想将 Vitest 用作类型检查器，请使用 expectTypeOf 或 assertType。

## soft
- **Type:** `ExpectStatic & (actual: any) => Assertions`

`expect.soft` 的功能类似于 `expect`，但在断言失败时不会终止测试执行，而是继续运行并将失败标记为测试失败。测试期间遇到的所有错误将一直显示，直到测试完成。

它也可以与 `expect` 一起使用。如果 `expect` 断言失败，测试将终止，所有错误将被显示。

> **WARNING**
> expect.soft 只能在测试函数内部使用。

## not
使用 `not` 将否定断言。例如，以下代码断言 `input` 的值不等于 `2`。如果相等，断言将抛出一个错误，测试将失败。

## toBe
- **Type:** `(value: any) => Awaitable<void>`

`toBe` 可用于断言基本类型是否相等，或者对象是否共享相同的引用。它相当于调用 `expect(Object.is(3, 3)).toBe(true)`。如果对象不相同，但您想检查它们的结构是否相同，可以使用 `toEqual`。

例如，下面的代码检查 trader 是否有 13 个苹果。

尽量不要将 `toBe` 用于浮点数。由于 JavaScript 对浮点数进行舍入，`0.1 + 0.2` 并不严格等于 `0.3`。要可靠地断言浮点数，请使用 `toBeCloseTo` 断言。

## toBeCloseTo
- **Type:** `(value: number, numDigits?: number) => Awaitable<void>`

使用 `toBeCloseTo` 比较浮点数。可选的 `numDigits` 参数限制检查小数点**后**的位数。例如：

## toBeDefined
- **Type:** `() => Awaitable<void>`

`toBeDefined` 断言该值不等于 `undefined`。一个有用的场景是检查函数是否_返回_了任何内容。

## toBeUndefined
- **Type:** `() => Awaitable<void>`

与 `toBeDefined` 相反，`toBeUndefined` 断言该值_等于_ `undefined`。一个有用的场景是检查函数是否没有_返回_任何内容。

## toBeTruthy
- **Type:** `() => Awaitable<void>`

`toBeTruthy` 断言该值在转换为布尔值时是 true。如果您不关心具体值，只想知道它可以转换为 `true`，这很有用。

例如，对于以下代码，您不关心 `stocks.getInfo` 的返回值——它可能是一个复杂对象、字符串或其他任何内容。代码仍然可以正常工作。

因此，如果您想测试 `stocks.getInfo` 是否为真值，可以这样写：

在 JavaScript 中，除了 `false`、`null`、`undefined`、`NaN`、`0`、`-0`、`0n`、`""` 和 `document.all` 之外，所有值都是真值。

## toBeFalsy
- **Type:** `() => Awaitable<void>`

`toBeFalsy` 断言该值在转换为布尔值时是 false。如果您不关心具体值，只想知道它是否可以转换为 `false`，这很有用。

例如，对于以下代码，您不关心 `stocks.stockFailed` 的返回值——它可能返回任何假值，但代码仍然可以正常工作。

因此，如果您想测试 `stocks.stockFailed` 是否为假值，可以这样写：

在 JavaScript 中，除了 `false`、`null`、`undefined`、`NaN`、`0`、`-0`、`0n`、`""` 和 `document.all` 之外，所有值都是真值。

## toBeNull
- **Type:** `() => Awaitable<void>`

`toBeNull` 简单地断言某个值是否为 `null`。是 `.toBe(null)` 的别名。

## toBeNaN
- **Type:** `() => Awaitable<void>`

`toBeNaN` 简单地断言某个值是否为 `NaN`。是 `.toBe(NaN)` 的别名。

## toBeTypeOf
- **Type:** `(c: 'bigint' | 'boolean' | 'function' | 'number' | 'object' | 'string' | 'symbol' | 'undefined') => Awaitable<void>`

`toBeTypeOf` 断言实际值是否属于接收到的类型。

## toBeInstanceOf
- **Type:** `(c: any) => Awaitable<void>`

`toBeInstanceOf` 断言实际值是否是接收到的类的实例。

## toBeGreaterThan
- **Type:** `(n: number | bigint) => Awaitable<void>`

`toBeGreaterThan` 断言实际值是否大于接收到的值。相等的值将使测试失败。

## toBeGreaterThanOrEqual
- **Type:** `(n: number | bigint) => Awaitable<void>`

`toBeGreaterThanOrEqual` 断言实际值是否大于或等于接收到的值。

## toBeLessThan
- **Type:** `(n: number | bigint) => Awaitable<void>`

`toBeLessThan` 断言实际值是否小于接收到的值。相等的值将使测试失败。

## toBeLessThanOrEqual
- **Type:** `(n: number | bigint) => Awaitable<void>`

`toBeLessThanOrEqual` 断言实际值是否小于或等于接收到的值。

## toEqual
- **Type:** `(received: any) => Awaitable<void>`

`toEqual` 断言实际值是否等于接收到的值，或者如果是对象，是否具有相同的结构（递归比较）。您可以在以下示例中看到 `toEqual` 和 `toBe` 之间的区别：

> **WARNING**
> 不会对 Error 对象执行深度相等比较。只有 Error 的 message 属性会被考虑用于相等性比较。要自定义相等性以检查 message 以外的属性，请使用 expect.addEqualityTesters。要测试是否抛出了某些内容，请使用 toThrowError 断言。

## toStrictEqual
- **Type:** `(received: any) => Awaitable<void>`

`toStrictEqual` 断言实际值是否等于接收到的值，或者如果是对象，是否具有相同的结构（递归比较），并且类型相同。

与 `.toEqual` 的区别：

- 键值为 `undefined` 的属性会被检查。例如，使用 `.toStrictEqual` 时，`{a: undefined, b: 2}` 与 `{b: 2}` 不匹配。
- 数组稀疏性会被检查。例如，使用 `.toStrictEqual` 时，`[, 1]` 与 `[undefined, 1]` 不匹配。
- 对象类型会被检查是否相等。例如，具有字段 `a` 和 `b` 的类实例与具有字段 `a` 和 `b` 的字面量对象不相等。

## toContain
- **Type:** `(received: string) => Awaitable<void>`

`toContain` 断言实际值是否在数组中。`toContain` 也可以检查一个字符串是否是另一个字符串的子串。从 Vitest 1.0 开始，如果您在类似浏览器的环境中运行测试，此断言还可以检查 class 是否包含在 `classList` 中，或者一个元素是否包含在另一个元素内。

## toContainEqual
- **Type:** `(received: any) => Awaitable<void>`

`toContainEqual` 断言数组中是否包含具有特定结构和值的项。它类似于对每个元素应用 `toEqual`。

## toHaveLength
- **Type:** `(received: number) => Awaitable<void>`

`toHaveLength` 断言一个对象是否具有 `.length` 属性，并且该属性设置为特定的数值。

## toHaveProperty
- **Type:** `(key: any, received?: any) => Awaitable<void>`

`toHaveProperty` 断言在提供的引用 `key` 处，对象是否存在某个属性。

您可以提供一个可选的 value 参数（也称为深度相等），类似于 `toEqual` 匹配器，用于比较接收到的属性值。

## toMatch
- **Type:** `(received: string | regexp) => Awaitable<void>`

`toMatch` 断言一个字符串是否匹配正则表达式或另一个字符串。

## toMatchObject
- **Type:** `(received: object | array) => Awaitable<void>`

`toMatchObject` 断言一个对象是否匹配另一个对象属性的子集。

您也可以传入一个对象数组。如果您想检查两个数组的元素数量是否匹配，这很有用，与 `arrayContaining` 不同，后者允许接收到的数组包含额外的元素。

## toThrowError
- Type: (received: any) => Awaitable<void>
- Alias: toThrow

`toThrowError` 断言一个函数在被调用时是否抛出错误。

您可以提供一个可选的参数来测试是否抛出了特定的错误：

- 正则表达式：错误消息匹配该模式
- 字符串：错误消息包含该子串

> **TIP**
> 您必须将代码包装在一个函数中，否则错误将不会被捕获，测试将失败。

例如，如果我们想测试 `getFruitStock('pineapples')` 是否抛出错误，可以这样写：

> **TIP**
> 要测试异步函数，请与 rejects 结合使用。

## toMatchSnapshot
- **Type:** `<T>(shape?: Partial<T> | string, message?: string) => void`

这确保了一个值与最新的快照匹配。

您可以提供一个可选的 `hint` 字符串参数，该参数会附加到测试名称中。尽管 Vitest 总是在快照名称末尾追加一个数字，但在单个 it 或 test 块中，简短的描述性提示可能比数字更有用，用于区分多个快照。Vitest 在相应的 `.snap` 文件中按名称对快照进行排序。

> **TIP**
> 当快照不匹配并导致测试失败时，如果该不匹配是预期的，您可以按 u 键一次性更新快照。或者，您可以传递 -u 或 --update CLI 选项，使 Vitest 始终更新测试。

您还可以提供一个对象的形状，如果您只是测试对象的形状，而不需要它 100% 兼容：

## toMatchInlineSnapshot
- **Type:** `<T>(shape?: Partial<T> | string, snapshot?: string, message?: string) => void`

这确保了一个值与最新的快照匹配。

Vitest 在测试文件中添加并更新匹配器中的 inlineSnapshot 字符串参数（而不是外部的 `.snap` 文件）。

您还可以提供一个对象的形状，如果您只是测试对象的形状，而不需要它 100% 兼容：

## toMatchFileSnapshot 0.30.0+
- **Type:** `<T>(filepath: string, message?: string) => Promise<void>`

将快照与显式指定的文件内容进行比较或更新（而不是 `.snap` 文件）。

请注意，由于文件系统操作是异步的，您需要使用 `await` 配合 `toMatchFileSnapshot()`。

## toThrowErrorMatchingSnapshot
- **Type:** `(message?: string) => void`

与 `toMatchSnapshot` 相同，但期望的值与 `toThrowError` 相同。

## toThrowErrorMatchingInlineSnapshot
- **Type:** `(snapshot?: string, message?: string) => void`

与 `toMatchInlineSnapshot` 相同，但期望的值与 `toThrowError` 相同。

## toHaveBeenCalled
- **Type:** `() => Awaitable<void>`

此断言用于测试一个函数是否已被调用。需要将一个 spy 函数传递给 `expect`。

## toHaveBeenCalledTimes
- **Type**: `(amount: number) => Awaitable<void>`

此断言检查一个函数是否被调用了特定次数。需要将一个 spy 函数传递给 `expect`。

## toHaveBeenCalledWith
- **Type**: `(...args: any[]) => Awaitable<void>`

此断言检查一个函数是否至少被调用过一次，并且带有特定的参数。需要将一个 spy 函数传递给 `expect`。

## toHaveBeenLastCalledWith
- **Type**: `(...args: any[]) => Awaitable<void>`

此断言检查一个函数在其最后一次调用时是否带有特定的参数。需要将一个 spy 函数传递给 `expect`。

## toHaveBeenNthCalledWith
- **Type**: `(time: number, ...args: any[]) => Awaitable<void>`

此断言检查一个函数在第特定次调用时是否带有特定的参数。计数从 1 开始。因此，要检查第二次调用，您可以写 `.toHaveBeenNthCalledWith(2, ...)`。

需要将一个 spy 函数传递给 `expect`。

## toHaveReturned
- **Type**: `() => Awaitable<void>`

此断言检查一个函数是否至少成功返回了一个值（即没有抛出错误）。需要将一个 spy 函数传递给 `expect`。

## toHaveReturnedTimes
- **Type**: `(amount: number) => Awaitable<void>`

此断言检查一个函数是否成功返回了确切次数的值（即没有抛出错误）。需要将一个 spy 函数传递给 `expect`。

## toHaveReturnedWith
- **Type**: `(returnValue: any) => Awaitable<void>`

您可以调用此断言来检查一个函数是否至少成功返回了一次带有特定参数的值。需要将一个 spy 函数传递给 `expect`。

## toHaveLastReturnedWith
- **Type**: `(returnValue: any) => Awaitable<void>`

您可以调用此断言来检查一个函数在其最后一次调用时是否成功返回了带有特定参数的值。需要将一个 spy 函数传递给 `expect`。

## toHaveNthReturnedWith
- **Type**: `(time: number, returnValue: any) => Awaitable<void>`

您可以调用此断言来检查一个函数在第特定次调用时是否成功返回了带有特定参数的值。需要将一个 spy 函数传递给 `expect`。

## toSatisfy
- **Type:** `(predicate: (value: any) => boolean) => Awaitable<void>`

此断言检查一个值是否满足某个谓词。

## resolves
- **Type:** `Promisify<Assertions>`

`resolves` 旨在消除断言异步代码时的样板代码。使用它可以从待处理的 promise 中解包值，并使用通常的断言来断言其值。如果 promise 拒绝，断言将失败。

它返回相同的 `Assertions` 对象，但所有匹配器现在返回 `Promise`，因此您需要 `await` 它。同样适用于 `chai` 断言。

例如，如果您有一个函数，它进行 API 调用并返回一些数据，您可以使用以下代码来断言其返回值：

> **WARNING**
> 如果未对断言进行 await，那么您将得到一个每次都会通过的假阳性测试。为了确保断言确实被调用了，您可以使用 expect.assertions(number)。

## rejects
- **Type:** `Promisify<Assertions>`

`rejects` 旨在消除断言异步代码时的样板代码。使用它可以解包 promise 被拒绝的原因，并使用通常的断言来断言其值。如果 promise 成功解决，断言将失败。

它返回相同的 `Assertions` 对象，但所有匹配器现在返回 `Promise`，因此您需要 `await` 它。同样适用于 `chai` 断言。

例如，如果您有一个在调用时失败的函数，您可以使用以下代码来断言原因：

> **WARNING**
> 如果未对断言进行 await，那么您将得到一个每次都会通过的假阳性测试。为了确保断言确实被调用了，您可以使用 expect.assertions(number)。

## expect.assertions
- **Type:** `(count: number) => void`

在测试通过或失败后，验证测试期间是否调用了特定数量的断言。一个有用的场景是检查异步代码是否被调用。

例如，如果我们有一个异步调用两个匹配器的函数，我们可以断言它们确实被调用了。

> **WARNING**
> 当在异步并发测试中使用断言时，必须使用本地测试上下文中的 expect，以确保检测到正确的测试。

## expect.hasAssertions
- **Type:** `() => void`

在测试通过或失败后，验证测试期间是否至少调用了一个断言。一个有用的场景是检查异步代码是否被调用。

例如，如果您有一个调用回调的代码，我们可以在回调内部进行断言，但如果我们不检查断言是否被调用，测试将始终通过。

## expect.unreachable
- **Type:** `(message?: string) => never`

此方法用于断言某行代码永远不应被执行到。

例如，如果我们想测试 `build()` 因为接收到的目录没有 `src` 文件夹而抛出异常，并且还要分别处理每个错误，我们可以这样做：

## expect.anything
- **Type:** `() => any`

此非对称匹配器在与相等性检查一起使用时，将始终返回 `true`。如果您只想确保属性存在，这很有用。

## expect.any
- **Type:** `(constructor: unknown) => any`

此非对称匹配器在与相等性检查一起使用时，仅当值是指定构造函数的实例时才返回 `true`。如果您有一个每次生成的值，并且您只想知道它存在且具有正确的类型，这很有用。

## expect.closeTo 1.0.0+
- **Type:** `(expected: any, precision?: number) => any`

`expect.closeTo` 用于比较对象属性或数组项中的浮点数。如果您需要比较一个数字，请改用 `.toBeCloseTo`。

可选的 `numDigits` 参数限制检查小数点**后**的位数。对于默认值 `2`，测试标准是 `Math.abs(expected - received) < 0.005（即 10 ** -2 / 2）`。

例如，以下测试以 5 位精度通过：

## expect.arrayContaining
- **Type:** `<T>(expected: T[]) => any`

当与相等性检查一起使用时，此非对称匹配器将返回 `true`，如果该值是一个数组并且包含指定的项。

> **TIP**
> 您可以对此匹配器使用 expect.not 来否定期望值。

## expect.objectContaining
- **Type:** `(expected: any) => any`

当与相等性检查一起使用时，此非对称匹配器将返回 `true`，如果该值具有相似的形状。

> **TIP**
> 您可以对此匹配器使用 expect.not 来否定期望值。

## expect.stringContaining
- **Type:** `(expected: any) => any`

当与相等性检查一起使用时，此非对称匹配器将返回 `true`，如果该值是一个字符串并且包含指定的子串。

> **TIP**
> 您可以对此匹配器使用 expect.not 来否定期望值。

## expect.stringMatching
- **Type:** `(expected: any) => any`

当与相等性检查一起使用时，此非对称匹配器将返回 `true`，如果该值是一个字符串并且包含指定的子串，或者该字符串匹配一个正则表达式。

> **TIP**
> 您可以对此匹配器使用 expect.not 来否定期望值。

## expect.addSnapshotSerializer
- **Type:** `(plugin: PrettyFormatPlugin) => void`

此方法添加在创建快照时调用的自定义序列化器。这是一个高级功能——如果您想了解更多，请阅读有关自定义序列化器的指南。

如果您要添加自定义序列化器，您应该在 setupFiles 内部调用此方法。这将影响每个快照。

> **TIP**
> 如果您以前将 Vue CLI 与 Jest 一起使用，您可能需要安装 jest-serializer-vue。否则，您的快照将被包裹在字符串中，导致 " 被转义。

## expect.extend
- **Type:** `(matchers: MatchersObject) => void`

您可以使用自己的匹配器扩展默认匹配器。此函数用于使用自定义匹配器扩展匹配器对象。

当您以这种方式定义匹配器时，您还创建了可以像 `expect.stringContaining` 一样使用的非对称匹配器。

> **TIP**
> 如果您希望您的匹配器出现在每个测试中，您应该在 setupFiles 内部调用此方法。

此函数与 Jest 的 `expect.extend` 兼容，因此任何使用它来创建自定义匹配器的库都可以与 Vitest 一起使用。

如果您使用 TypeScript，从 Vitest 0.31.0 开始，您可以在环境声明文件（例如：`vitest.d.ts`）中使用以下代码扩展默认的 `Assertion` 接口：

> **WARNING**
> 不要忘记将环境声明文件包含在您的 tsconfig.json 中。

> **TIP**
> 如果您想了解更多，请查看扩展匹配器的指南。

## expect.addEqualityTesters 1.2.0+
- **Type:** `(tester: Array<Tester>) => void`

您可以使用此方法定义自定义测试器，这些测试器是由匹配器使用的方法，用于测试两个对象是否相等。它与 Jest 的 `expect.addEqualityTesters` 兼容。
