# expect-typeof

> **警告**
> 在运行时此函数不执行任何操作。要启用类型检查，请不要忘记传入 --typecheck 标志。

- **类型：** `<T>(a: unknown) => ExpectTypeOf`

## not
- **类型：** `ExpectTypeOf`

你可以使用 `.not` 属性来否定所有断言。

## toEqualTypeOf
- **类型：** `<T>(expected: T) => void`

此匹配器将检查类型是否完全相等。如果两个对象有不同的值但具有相同的类型，此匹配器不会失败。但如果一个对象缺少某个属性，则会失败。

## toMatchTypeOf
- **类型：** `<T>(expected: T) => void`

此匹配器检查期望类型是否扩展了提供的类型。它与 `toEqual` 不同，更类似于 [expect's](/api/expect) 的 `toMatchObject()`。使用此匹配器，你可以检查一个对象是否"匹配"某个类型。

## extract
- **类型：** `ExpectTypeOf<ExtractedUnion>`

你可以使用 `.extract` 来缩小类型范围以进行进一步测试。

> **警告**
> 如果在联合类型中未找到任何类型，`.extract` 将返回 never。

## exclude
- **类型：** `ExpectTypeOf<NonExcludedUnion>`

你可以使用 `.exclude` 从联合类型中移除类型以进行进一步测试。

> **警告**
> 如果在联合类型中未找到任何类型，`.exclude` 将返回 never。

## returns
- **类型：** `ExpectTypeOf<ReturnValue>`

你可以使用 `.returns` 提取函数类型的返回值。

> **警告**
> 如果用于非函数类型，它将返回 never，因此你将无法将其与其他匹配器链式调用。

## parameters
- **类型：** `ExpectTypeOf<Parameters>`

你可以使用 `.parameters` 提取函数参数以对其值进行断言。参数以数组形式返回。

> **警告**
> 如果用于非函数类型，它将返回 never，因此你将无法将其与其他匹配器链式调用。

> **提示**
> 你也可以使用 `.toBeCallableWith` 匹配器作为更具表现力的断言。

## parameter
- **类型：** `(nth: number) => ExpectTypeOf`

你可以使用 `.parameter(number)` 调用提取某个函数参数以执行其他断言。

> **警告**
> 如果用于非函数类型，它将返回 never，因此你将无法将其与其他匹配器链式调用。

## constructorParameters
- **类型：** `ExpectTypeOf<ConstructorParameters>`

你可以使用此方法将构造函数参数作为值数组提取出来，并对它们执行断言。

> **警告**
> 如果用于非函数类型，它将返回 never，因此你将无法将其与其他匹配器链式调用。

> **提示**
> 你也可以使用 `.toBeConstructibleWith` 匹配器作为更具表现力的断言。

## instance
- **类型：** `ExpectTypeOf<ConstructableInstance>`

此属性提供对可在提供的类实例上执行的匹配器的访问。

> **警告**
> 如果用于非函数类型，它将返回 never，因此你将无法将其与其他匹配器链式调用。

## items
- **类型：** `ExpectTypeOf<T>`

你可以使用 `.items` 获取数组元素类型以执行进一步断言。

## resolves
- **类型：** `ExpectTypeOf<ResolvedPromise>`

此匹配器提取 `Promise` 的解析值，以便你可以对其执行其他断言。

> **警告**
> 如果用于非 Promise 类型，它将返回 never，因此你将无法将其与其他匹配器链式调用。

## guards
- **类型：** `ExpectTypeOf<Guard>`

此匹配器提取守卫值（例如 `v is number`），以便你可以对其执行断言。

> **警告**
> 如果值不是守卫函数，则返回 never，因此你将无法将其与其他匹配器链式调用。

## asserts
- **类型：** `ExpectTypeOf<Assert>`

此匹配器提取断言值（例如 `assert v is number`），以便你可以对其执行断言。

> **警告**
> 如果值不是断言函数，则返回 never，因此你将无法将其与其他匹配器链式调用。

## toBeAny
- **类型：** `() => void`

使用此匹配器，你可以检查提供的类型是否为 `any` 类型。如果类型过于具体，测试将失败。

## toBeUnknown
- **类型：** `() => void`

此匹配器检查提供的类型是否为 `unknown` 类型。

## toBeNever
- **类型：** `() => void`

此匹配器检查提供的类型是否为 `never` 类型。

## toBeFunction
- **类型：** `() => void`

此匹配器检查提供的类型是否为 `function`。

## toBeObject
- **类型：** `() => void`

此匹配器检查提供的类型是否为 `object`。

## toBeArray
- **类型：** `() => void`

此匹配器检查提供的类型是否为 `Array<T>`。

## toBeString
- **类型：** `() => void`

此匹配器检查提供的类型是否为 `string`。

## toBeBoolean
- **类型：** `() => void`

此匹配器检查提供的类型是否为 `boolean`。

## toBeVoid
- **类型：** `() => void`

此匹配器检查提供的类型是否为 `void`。

## toBeSymbol
- **类型：** `() => void`

此匹配器检查提供的类型是否为 `symbol`。

## toBeNull
- **类型：** `() => void`

此匹配器检查提供的类型是否为 `null`。

## toBeUndefined
- **类型：** `() => void`

此匹配器检查提供的类型是否为 `undefined`。

## toBeNullable
- **类型：** `() => void`

此匹配器检查你是否可以对提供的类型使用 `null` 或 `undefined`。

## toBeCallableWith
- **类型：** `() => void`

此匹配器确保你可以使用一组参数调用提供的函数。

> **警告**
> 如果用于非函数类型，它将返回 never，因此你将无法将其与其他匹配器链式调用。

## toBeConstructibleWith
- **类型：** `() => void`

此匹配器确保你可以使用一组构造函数参数创建新实例。

> **警告**
> 如果用于非函数类型，它将返回 never，因此你将无法将其与其他匹配器链式调用。

## toHaveProperty
- **类型：** `<K extends keyof T>(property: K) => ExpectTypeOf<T[K>`

此匹配器检查提供的对象上是否存在某个属性。如果存在，它还会返回该属性类型的同一组匹配器，以便你可以逐个链式调用断言。
