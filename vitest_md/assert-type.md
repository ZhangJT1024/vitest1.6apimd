# assert-type

> **WARNING**
> 在运行时，此函数不执行任何操作。要启用类型检查，别忘了传入 --typecheck 标志。

- **Type:** `<T>(value: T): void`

你可以使用此函数作为 [expectTypeOf](/api/expect-typeof) 的替代方案，以轻松断言参数类型与传入的泛型类型相等。


assertType 断言类型
WARNING 警告

During runtime this function doesn't do anything. To enable typechecking, don't forget to pass down --typecheck flag.
在运行时，此函数不执行任何操作。要 启用类型检查，请务必传入 --typecheck 标志。

Type: <T>(value: T): void 类型： <T>(value: T): void
You can use this function as an alternative for expectTypeOf to easily assert that the argument type is equal to the generic provided.
你可以将此函数用作expectTypeOf的替代方案，以轻松断言参数类型与提供的泛型类型相等。

ts
import { assertType } from 'vitest'

function concat(a: string, b: string): string
function concat(a: number, b: number): number
function concat(a: string | number, b: string | number): string | number

assertType<string>(concat('a', 'b'))
assertType<number>(concat(1, 2))
// @ts-expect-error wrong types
assertType(concat('a', 2))