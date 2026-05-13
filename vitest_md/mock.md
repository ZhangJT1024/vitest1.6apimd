# Mock 函数

你可以使用 `vi.fn` 方法创建一个 mock 函数来追踪其执行。如果你想追踪一个已有对象上的方法，可以使用 `vi.spyOn` 方法：

你应该在 [expect](/api/expect) 上使用 mock 断言（例如 [toHaveBeenCalled](/api/expect#tohavebeencalled)）来断言 mock 结果。本 API 参考描述了可用于操作 mock 行为的属性和方法。

## getMockImplementation
- **Type:** `(...args: any) => any`

如果有的话，返回当前的 mock 实现。

如果 mock 是通过 [vi.fn](/api/vi#vi-fn) 创建的，它会将传入的方法视为 mock 实现。

如果 mock 是通过 [vi.spyOn](/api/vi#vi-spyon) 创建的，除非提供了自定义实现，否则将返回 `undefined`。

## getMockName
- **Type:** `() => string`

用于返回通过 `.mockName(name)` 方法赋予 mock 的名称。

## mockClear
- **Type:** `() => MockInstance`

清除所有调用信息。调用后，`.mock` 上的所有属性将返回空状态。此方法不会重置实现。如果你需要在不同断言之间清理 mock，这很有用。

如果你希望每个测试自动调用此方法，可以在配置中启用 [clearMocks](/config/#clearmocks) 设置。

## mockName
- **Type:** `(name: string) => MockInstance`

设置内部 mock 名称。当断言失败时，有助于查看 mock 的名称。

## mockImplementation
- **Type:** `(fn: Function) => MockInstance`

接受一个函数，该函数将用作 mock 的实现。

## mockImplementationOnce
- **Type:** `(fn: Function) => MockInstance`

接受一个函数，该函数将在下一次调用时用作 mock 的实现。可以链式调用，以便多次函数调用产生不同的结果。

当模拟函数用尽所有实现时，它将调用通过 `vi.fn(() => defaultValue)` 或 `.mockImplementation(() => defaultValue)` 设置的默认实现（如果它们被调用过）：

## withImplementation
- **Type:** `(fn: Function, callback: () => void) => MockInstance`
- **Type:** `(fn: Function, callback: () => Promise<unknown>) => Promise<MockInstance>`

在执行回调期间临时覆盖原始的 mock 实现。

可以与异步回调一起使用。之后需要使用 await 等待该方法以恢复原始实现。

注意，此方法优先于 `mockImplementationOnce`。

## mockRejectedValue
- **Type:** `(value: any) => MockInstance`

接受一个错误，当异步函数被调用时将被 reject。

## mockRejectedValueOnce
- **Type:** `(value: any) => MockInstance`

接受一个值，该值将在下一次函数调用时被 reject。如果链式调用，每次连续调用都会 reject 指定的值。

## mockReset
- **Type:** `() => MockInstance`

执行 `mockClear` 的操作，并将内部实现改为空函数（调用时返回 `undefined`）。这也会重置所有 "once" 实现。当你想要将 mock 完全重置为默认状态时，这很有用。

如果你希望每个测试自动调用此方法，可以在配置中启用 [mockReset](/config/#mockreset) 设置。

## mockRestore
- **Type:** `() => MockInstance`

执行 `mockReset` 的操作，并将内部实现恢复到原始函数。

注意，从 `vi.fn()` 恢复 mock 会将实现设置为返回 `undefined` 的空函数。从 `vi.fn(impl)` 恢复会将实现恢复为 `impl`。

如果你希望每个测试自动调用此方法，可以在配置中启用 [restoreMocks](/config/#restoremocks) 设置。

## mockResolvedValue
- **Type:** `(value: any) => MockInstance`

接受一个值，当异步函数被调用时将被 resolve。

## mockResolvedValueOnce
- **Type:** `(value: any) => MockInstance`

接受一个值，该值将在下一次函数调用时被 resolve。如果链式调用，每次连续调用都会 resolve 指定的值。

## mockReturnThis
- **Type:** `() => MockInstance`

当你需要从方法返回 `this` 上下文而不调用实际实现时使用。这是以下写法的简写：

## mockReturnValue
- **Type:** `(value: any) => MockInstance`

接受一个值，每当调用 mock 函数时将返回该值。

## mockReturnValueOnce
- **Type:** `(value: any) => MockInstance`

接受一个值，该值将在下一次函数调用时返回。如果链式调用，每次连续调用都将返回指定的值。

当没有更多 `mockReturnValueOnce` 值可用时，mock 将回退到先前定义的实现（如果有的话）。

## mock.calls
这是一个包含每次调用的所有参数的数组。数组中的每一项都是该次调用的参数。

## mock.lastCall
包含最后一次调用的参数。如果 mock 没有被调用，将返回 `undefined`。

## mock.results
这是一个包含函数所有 `返回` 值的数组。数组中的每一项都是一个包含 `type` 和 `value` 属性的对象。可用的类型有：

- `'return'` - 函数返回而未抛出。
- `'throw'` - 函数抛出了一个值。

`value` 属性包含返回的值或抛出的错误。如果函数返回了一个 promise，`value` 将是 _resolved_ 后的值，而不是实际的 `Promise`，除非它从未被 resolve。

## mock.invocationCallOrder
mock 的执行顺序。返回一个在所有已定义 mock 之间共享的数字数组。

## mock.instances
这是一个数组，包含当使用 `new` 关键字调用 mock 时实例化的所有实例。注意，这是函数的实际上下文（`this`），而不是返回值。

> **警告**
> 如果 mock 使用 new MyClass() 实例化，那么 mock.instances 将是一个包含一个值的数组：
> 如果你从构造函数返回值，它不会出现在 instances 数组中，而是出现在 results 中：
