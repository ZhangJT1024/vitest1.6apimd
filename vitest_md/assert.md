# Assert API

Vitest 从 [chai](https://www.chaijs.com/api/assert/) 重新导出 `assert` 方法，用于验证不变性。

## assert
- **类型:** `(expression: any, message?: string) => asserts expression`

断言给定的 `expression` 为真值，否则断言失败。

## fail
- **类型:**(message?: string) => never<T>(actual: T, expected: T, message?: string, operator?: string) => never

强制断言失败。

## isOk
- **类型:** `<T>(value: T, message?: string) => void`
- **别名** `ok`

断言给定的 `value` 为真值。

## isNotOk
- **类型:** `<T>(value: T, message?: string) => void`
- **别名** `notOk`

断言给定的 `value` 为假值。

## equal
- **类型:** `<T>(actual: T, expected: T, message?: string) => void`

断言 `actual` 和 `expected` 非严格相等（==）。

## notEqual
- **类型:** `<T>(actual: T, expected: T, message?: string) => void`

断言 `actual` 和 `expected` 非严格不相等（!=）。

## strictEqual
- **类型:** `<T>(actual: T, expected: T, message?: string) => void`

断言 `actual` 和 `expected` 严格相等（===）。

## deepEqual
- **类型:** `<T>(actual: T, expected: T, message?: string) => void`

断言 `actual` 与 `expected` 深度相等。

## notDeepEqual
- **类型:** `<T>(actual: T, expected: T, message?: string) => void`

断言 `actual` 与 `expected` 不深度相等。

## isAbove
- **类型:** `(valueToCheck: number, valueToBeAbove: number, message?: string) => void`

断言 `valueToCheck` 严格大于（>）`valueToBeAbove`。

## isAtLeast
- **类型:** `(valueToCheck: number, valueToBeAtLeast: number, message?: string) => void`

断言 `valueToCheck` 大于或等于（>=）`valueToBeAtLeast`。

## isBelow
- **类型:** `(valueToCheck: number, valueToBeBelow: number, message?: string) => void`

断言 `valueToCheck` 严格小于（<）`valueToBeBelow`。

## isAtMost
- **类型:** `(valueToCheck: number, valueToBeAtMost: number, message?: string) => void`

断言 `valueToCheck` 小于或等于（<=）`valueToBeAtMost`。

## isTrue
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 为 true。

## isNotTrue
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 不为 true。

## isFalse
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 为 false。

## isNotFalse
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 不为 false。

## isNull
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 为 null。

## isNotNull
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 不为 null。

## isNaN
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 为 NaN。

## isNotNaN
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 不为 NaN。

## exists
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 既不是 null 也不是 undefined。

## notExists
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 是 null 或 undefined。

## isUndefined
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 为 undefined。

## isDefined
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 不为 undefined。

## isFunction
- **类型:** `<T>(value: T, message?: string) => void`
- **别名:** `isCallable` 断言 `value` 是一个函数。

## isNotFunction
- **类型:** `<T>(value: T, message?: string) => void`
- **别名:** `isNotCallable`

断言 `value` 不是一个函数。

## isObject
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 是 Object 类型的对象（由 Object.prototype.toString 确定）。该断言不匹配子类对象。

## isNotObject
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 不是 Object 类型的对象（由 Object.prototype.toString 确定）。该断言不匹配子类对象。

## isArray
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 是一个数组。

## isNotArray
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 不是一个数组。

## isString
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 是一个字符串。

## isNotString
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 不是一个字符串。

## isNumber
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 是一个数字。

## isNotNumber
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 不是一个数字。

## isFinite
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 是一个有限数字（不是 NaN 或 Infinity）。

## isBoolean
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 是一个布尔值。

## isNotBoolean
- **类型:** `<T>(value: T, message?: string) => void`

断言 `value` 不是一个布尔值。

## typeOf
- **类型:** `<T>(value: T, name: string, message?: string) => void`

断言 `value` 的类型为 `name`，由 Object.prototype.toString 确定。

## notTypeOf
- **类型:** `<T>(value: T, name: string, message?: string) => void`

断言 `value` 的类型不为 `name`，由 Object.prototype.toString 确定。

## instanceOf
- **类型:** `<T>(value: T, constructor: Function, message?: string) => void`

断言 `value` 是 `constructor` 的实例。

## notInstanceOf
- **类型:** `<T>(value: T, constructor: Function, message?: string) => void`

断言 `value` 不是 `constructor` 的实例。

## include
- **类型:**(haystack: string, needle: string, message?: string) => void<T>(haystack: readonly T[] | ReadonlySet<T> | ReadonlyMap<any, T>, needle: T, message?: string) => void<T extends object>(haystack: WeakSet<T>, needle: T, message?: string) => void<T>(haystack: T, needle: Partial<T>, message?: string) => void

断言 `haystack` 包含 `needle`。可用于断言数组中的值、字符串中的子串或对象中的属性子集。

## notInclude
- **类型:**(haystack: string, needle: string, message?: string) => void<T>(haystack: readonly T[] | ReadonlySet<T> | ReadonlyMap<any, T>, needle: T, message?: string) => void<T extends object>(haystack: WeakSet<T>, needle: T, message?: string) => void<T>(haystack: T, needle: Partial<T>, message?: string) => void

断言 `haystack` 不包含 `needle`。可用于断言数组中不存在某个值、字符串中不存在某个子串或对象中不存在某个属性子集。

## deepInclude
- **类型:**
- `(haystack: string, needle: string, message?: string) => void`
- `<T>(haystack: readonly T[] | ReadonlySet<T> | ReadonlyMap<any, T>, needle: T, message?: string) => void`
- `<T>(haystack: T, needle: T extends WeakSet<any> ? never : Partial<T>, message?: string) => void`

断言 `haystack` 包含 `needle`。可用于断言数组中的值或对象中的属性子集。使用深度相等比较。

## notDeepInclude
- **类型:**(haystack: string, needle: string, message?: string) => void<T>(haystack: readonly T[] | ReadonlySet<T> | ReadonlyMap<any, T>, needle: T, message?: string) => void<T>(haystack: T, needle: T extends WeakSet<any> ? never : Partial<T>, message?: string) => void

断言 `haystack` 不包含 `needle`。可用于断言数组中不存在某个值或对象中不存在某个属性子集。使用深度相等比较。

## nestedInclude
- **类型:** `(haystack: any, needle: any, message?: string) => void`

断言 `haystack` 包含 `needle`。可用于断言对象中的属性子集。支持使用点和括号表示法引用嵌套属性。属性名中的 '[]' 和 '.' 可以使用双反斜杠进行转义。

## notNestedInclude
- **类型:** `(haystack: any, needle: any, message?: string) => void`

断言 `haystack` 不包含 `needle`。可用于断言对象中的属性子集。支持使用点和括号表示法引用嵌套属性。属性名中的 '[]' 和 '.' 可以使用双反斜杠进行转义。

## deepNestedInclude
- **类型:** `(haystack: any, needle: any, message?: string) => void`

断言 `haystack` 包含 `needle`。可用于断言对象中的属性子集并进行深度相等比较。支持使用点和括号表示法引用嵌套属性。属性名中的 '[]' 和 '.' 可以使用双反斜杠进行转义。

## notDeepNestedInclude
- **类型:** `(haystack: any, needle: any, message?: string) => void`

断言 `haystack` 不包含 `needle`。可用于断言对象中不存在某个属性子集并进行深度相等比较。支持使用点和括号表示法引用嵌套属性。属性名中的 '[]' 和 '.' 可以使用双反斜杠进行转义。

## ownInclude
- **类型:** `(haystack: any, needle: any, message?: string) => void`

断言 `haystack` 包含 `needle`。可用于断言对象中的属性子集，同时忽略继承的属性。

## notOwnInclude
- **类型:** `(haystack: any, needle: any, message?: string) => void`

断言 `haystack` 包含 `needle`。可用于断言对象中不存在某个属性子集，同时忽略继承的属性。

## deepOwnInclude
- **类型:** `(haystack: any, needle: any, message?: string) => void`

断言 `haystack` 包含 `needle`。可用于断言对象中的属性子集，同时忽略继承的属性并进行深度相等比较。

## notDeepOwnInclude
- **类型:** `(haystack: any, needle: any, message?: string) => void`

断言 `haystack` 不包含 `needle`。可用于断言对象中不存在某个属性子集，同时忽略继承的属性并进行深度相等比较。

## match
- **类型:** `(value: string, regexp: RegExp, message?: string) => void`

断言 `value` 匹配正则表达式 `regexp`。

## notMatch
- **类型:** `(value: string, regexp: RegExp, message?: string) => void`

断言 `value` 不匹配正则表达式 `regexp`。

## property
- **类型:** `<T>(object: T, property: string, message?: string) => void`

断言 `object` 具有名为 `property` 的直接或继承属性。

## notProperty
- **类型:** `<T>(object: T, property: string, message?: string) => void`

断言 `object` 不具有名为 `property` 的直接或继承属性。

## propertyVal
- **类型:** `<T, V>(object: T, property: string, value: V, message?: string) => void`

断言 `object` 具有名为 `property` 的直接或继承属性，且其值等于 `value`。使用严格相等检查（===）。

## notPropertyVal
- **类型:** `<T, V>(object: T, property: string, value: V, message?: string) => void`

断言 `object` 不具有名为 `property` 的直接或继承属性且其值等于 `value`。使用严格相等检查（===）。

## deepPropertyVal
- **类型:** `<T, V>(object: T, property: string, value: V, message?: string) => void`

断言 `object` 具有名为 `property` 的直接或继承属性，且其值等于 `value`。使用深度相等检查。

## notDeepPropertyVal
- **类型:** `<T, V>(object: T, property: string, value: V, message?: string) => void`

断言 `object` 不具有名为 `property` 的直接或继承属性且其值等于 `value`。使用深度相等检查。

## nestedProperty
- **类型:** `<T>(object: T, property: string, message?: string) => void`

断言 `object` 具有名为 `property` 的直接或继承属性，该属性可以是使用点和括号表示法进行嵌套引用的字符串。

## notNestedProperty
- **类型:** `<T>(object: T, property: string, message?: string) => void`

断言 `object` 不具有名为 `property` 的直接或继承属性，该属性可以是使用点和括号表示法进行嵌套引用的字符串。

## nestedPropertyVal
- **类型:** `<T>(object: T, property: string, value: any, message?: string) => void`

断言 `object` 具有名为 `property` 且值为 `value` 的属性。`property` 可以使用点和括号表示法进行嵌套引用。使用严格相等检查（===）。

## notNestedPropertyVal
- **类型:** `<T>(object: T, property: string, value: any, message?: string) => void`

断言 `object` 不具有名为 `property` 且值为 `value` 的属性。`property` 可以使用点和括号表示法进行嵌套引用。使用严格相等检查（===）。

## deepNestedPropertyVal
- **类型:** `<T>(object: T, property: string, value: any, message?: string) => void`

断言 `object` 具有名为 `property` 且值为 `value` 的属性。`property` 可以使用点和括号表示法进行嵌套引用。使用深度相等检查（===）。

## notDeepNestedPropertyVal
- **类型:** `<T>(object: T, property: string, value: any, message?: string) => void`

断言 `object` 不具有名为 `property` 且值为 `value` 的属性。`property` 可以使用点和括号表示法进行嵌套引用。使用深度相等检查。

## lengthOf
- **类型:** `<T extends { readonly length?: number | undefined } | { readonly size?: number | undefined }>(object: T, length: number, message?: string) => void`

断言 `object` 具有期望值的 `length` 或 `size`。

## hasAnyKeys
- **类型:** `<T>(object: T, keys: Array<Object | string> | { [key: string]: any }, message?: string) => void`

断言 `object` 至少包含提供的 `keys` 之一。你也可以提供一个单一对象代替键数组，其键将用作期望的键集合。

## hasAllKeys
- **类型:** `<T>(object: T, keys: Array<Object | string> | { [key: string]: any }, message?: string) => void`

断言 `object` 包含所有且仅包含提供的 `keys`。你也可以提供一个单一对象代替键数组，其键将用作期望的键集合。

## containsAllKeys
- **类型:** `<T>(object: T, keys: Array<Object | string> | { [key: string]: any }, message?: string) => void`

断言 `object` 包含所有提供的 `keys`，但可能还有未列出的更多键。你也可以提供一个单一对象代替键数组，其键将用作期望的键集合。

## doesNotHaveAnyKeys
- **类型:** `<T>(object: T, keys: Array<Object | string> | { [key: string]: any }, message?: string) => void`

断言 `object` 不包含任何提供的 `keys`。你也可以提供一个单一对象代替键数组，其键将用作期望的键集合。

## doesNotHaveAllKeys
- **类型:** `<T>(object: T, keys: Array<Object | string> | { [key: string]: any }, message?: string) => void`

断言 `object` 至少缺少一个提供的 `keys`。你也可以提供一个单一对象代替键数组，其键将用作期望的键集合。

## hasAnyDeepKeys
- **类型:** `<T>(object: T, keys: Array<Object | string> | { [key: string]: any }, message?: string) => void`

断言 `object` 至少包含提供的 `keys` 之一。由于 Set 和 Map 可以以对象作为键，你可以使用此断言进行深度比较。你也可以提供一个单一对象代替键数组，其键将用作期望的键集合。

## hasAllDeepKeys
- **类型:** `<T>(object: T, keys: Array<Object | string> | { [key: string]: any }, message?: string) => void`

断言 `object` 包含所有且仅包含提供的 `keys`。由于 Set 和 Map 可以以对象作为键，你可以使用此断言进行深度比较。你也可以提供一个单一对象代替键数组，其键将用作期望的键集合。

## containsAllDeepKeys
- **类型:** `<T>(object: T, keys: Array<Object | string> | { [key: string]: any }, message?: string) => void`

断言 `object` 包含所有提供的 `keys`。由于 Set 和 Map 可以以对象作为键，你可以使用此断言进行深度比较。你也可以提供一个单一对象代替键数组，其键将用作期望的键集合。

## doesNotHaveAnyDeepKeys
- **类型:** `<T>(object: T, keys: Array<Object | string> | { [key: string]: any }, message?: string) => void`

断言 `object` 不包含任何提供的 `keys`。由于 Set 和 Map 可以以对象作为键，你可以使用此断言进行深度比较。你也可以提供一个单一对象代替键数组，其键将用作期望的键集合。

## doesNotHaveAllDeepKeys
- **类型:** `<T>(object: T, keys: Array<Object | string> | { [key: string]: any }, message?: string) => void`

断言 `object` 至少缺少一个提供的 `keys`。由于 Set 和 Map 可以以对象作为键，你可以使用此断言进行深度比较。你也可以提供一个单一对象代替键数组，其键将用作期望的键集合。

## throws
- **类型:**(fn: () => void, errMsgMatcher?: RegExp | string, ignored?: any, message?: string) => void(fn: () => void, errorLike?: ErrorConstructor | Error | null, errMsgMatcher?: RegExp | string | null, message?: string) => void
- **别名:**throwThrow

如果 `errorLike` 是一个 Error 构造函数，则断言 `fn` 将抛出一个 `errorLike` 实例的错误。如果 errorLike 是一个 Error 实例，则断言抛出的错误与 `errorLike` 是同一个实例。如果提供了 `errMsgMatcher`，则还断言抛出的错误具有匹配 `errMsgMatcher` 的消息。

## doesNotThrow
- **类型:** `(fn: () => void, errMsgMatcher?: RegExp | string, ignored?: any, message?: string) => void`
- **类型:** `(fn: () => void, errorLike?: ErrorConstructor | Error | null, errMsgMatcher?: RegExp | string | null, message?: string) => void`

如果 `errorLike` 是一个 Error 构造函数，则断言 `fn` 不会抛出一个 `errorLike` 实例的错误。如果 errorLike 是一个 Error 实例，则断言抛出的错误与 `errorLike` 不是同一个实例。如果提供了 `errMsgMatcher`，则还断言抛出的错误不具有匹配 `errMsgMatcher` 的消息。

## operator
- **类型:** `(val1: OperatorComparable, operator: Operator, val2: OperatorComparable, message?: string) => void`

使用 `operator` 比较 `val1` 和 `val2`。

## closeTo
- **类型:** `(actual: number, expected: number, delta: number, message?: string) => void`
- **别名:** `approximately`

断言 `actual` 等于 `expected`，在 +/- `delta` 范围内。

## sameMembers
- **类型:** `<T>(set1: T[], set2: T[], message?: string) => void`

断言 `set1` 和 `set2` 具有相同的成员（顺序不限）。使用严格相等检查（===）。

## notSameMembers
- **类型:** `<T>(set1: T[], set2: T[], message?: string) => void`

断言 `set1` 和 `set2` 不具有相同的成员（顺序不限）。使用严格相等检查（===）。

## sameDeepMembers
- **类型:** `<T>(set1: T[], set2: T[], message?: string) => void`

断言 `set1` 和 `set2` 具有相同的成员（顺序不限）。使用深度相等检查。

## notSameDeepMembers
- **类型:** `<T>(set1: T[], set2: T[], message?: string) => void`

断言 `set1` 和 `set2` 不具有相同的成员（顺序不限）。使用深度相等检查。

## sameOrderedMembers
- **类型:** `<T>(set1: T[], set2: T[], message?: string) => void`

断言 `set1` 和 `set2` 具有相同的成员且顺序相同。使用严格相等检查（===）。

## notSameOrderedMembers
- **类型:** `<T>(set1: T[], set2: T[], message?: string) => void`

断言 `set1` 和 `set2` 具有相同的成员且顺序相同。使用严格相等检查（===）。

## sameDeepOrderedMembers
- **类型:** `<T>(set1: T[], set2: T[], message?: string) => void`

断言 `set1` 和 `set2` 具有相同的成员且顺序相同。使用深度相等检查。

## notSameDeepOrderedMembers
- **类型:** `<T>(set1: T[], set2: T[], message?: string) => void`

断言 `set1` 和 `set2` 不具有相同的成员且顺序相同。使用深度相等检查。

## includeMembers
- **类型:** `<T>(superset: T[], subset: T[], message?: string) => void`

断言 `subset` 以任意顺序包含在 `superset` 中。使用严格相等检查（===）。重复项被忽略。

## notIncludeMembers
- **类型:** `<T>(superset: T[], subset: T[], message?: string) => void`

断言 `subset` 不以任意顺序包含在 `superset` 中。使用严格相等检查（===）。重复项被忽略。

## includeDeepMembers
- **类型:** `<T>(superset: T[], subset: T[], message?: string) => void`

断言 `subset` 以任意顺序包含在 `superset` 中。使用深度相等检查。重复项被忽略。

## notIncludeDeepMembers
- **类型:** `<T>(superset: T[], subset: T[], message?: string) => void`

断言 `subset` 不以任意顺序包含在 `superset` 中。使用深度相等检查。重复项被忽略。

## includeOrderedMembers
- **类型:** `<T>(superset: T[], subset: T[], message?: string) => void`

断言 `subset` 以与 `superset` 第一个元素相同的起始顺序包含在 `superset` 中。使用严格相等检查（===）。

## notIncludeOrderedMembers
- **类型:** `<T>(superset: T[], subset: T[], message?: string) => void`

断言 `subset` 不以与 `superset` 第一个元素相同的起始顺序包含在 `superset` 中。使用严格相等检查（===）。

## includeDeepOrderedMembers
- **类型:** `<T>(superset: T[], subset: T[], message?: string) => void`

断言 `subset` 以与 `superset` 第一个元素相同的起始顺序包含在 `superset` 中。使用深度相等检查。

## notIncludeDeepOrderedMembers
- **类型:** `<T>(superset: T[], subset: T[], message?: string) => void`

断言 `subset` 不以与 `superset` 第一个元素相同的起始顺序包含在 `superset` 中。使用深度相等检查。

## oneOf
- **类型:** `<T>(inList: T, list: T[], message?: string) => void`

断言非对象、非数组值 `inList` 出现在扁平数组 `list` 中。

## changes
- **类型:** `<T>(modifier: Function, object: T, property: string, message?: string) => void`

断言 `modifier` 改变了 `object` 的 `property`。

## changesBy
- **类型:** `<T>(modifier: Function, object: T, property: string, change: number, message?: string) => void`

断言 `modifier` 将 `object` 的 `property` 改变了 `change`。

## doesNotChange
- **类型:** `<T>(modifier: Function, object: T, property: string, message?: string) => void`

断言 `modifier` 不会改变 `object` 的 `property`。

## changesButNotBy
- **类型:** `<T>(modifier: Function, object: T, property: string, change:number, message?: string) => void`

断言 `modifier` 不会将 `object` 的 `property` 或 `modifier` 的返回值改变 `change`。

## increases
- **类型:** `<T>(modifier: Function, object: T, property: string, message?: string) => void`

断言 `modifier` 增加了数值型 `object` 的 `property`。

## increasesBy
- **类型:** `<T>(modifier: Function, object: T, property: string, change: number, message?: string) => void`

断言 `modifier` 将数值型 `object` 的 `property` 或 `modifier` 的返回值增加了 `change`。

## doesNotIncrease
- **类型:** `<T>(modifier: Function, object: T, property: string, message?: string) => void`

断言 `modifier` 不会增加数值型 `object` 的 `property`。

## increasesButNotBy
- **类型:** `<T>(modifier: Function, object: T, property: string, change: number, message?: string) => void`

断言 `modifier` 不会将数值型 `object` 的 `property` 或 `modifier` 的返回值增加 `change`。

## decreases
- **类型:** `<T>(modifier: Function, object: T, property: string, message?: string) => void`

断言 `modifier` 减少了数值型 `object` 的 `property`。

## decreasesBy
- **类型:** `<T>(modifier: Function, object: T, property: string, change: number, message?: string) => void`

断言 `modifier` 将数值型 `object` 的 `property` 或 `modifier` 的返回值减少了 `change`。

## doesNotDecrease
- **类型:** `<T>(modifier: Function, object: T, property: string, message?: string) => void`

断言 `modifier` 不会减少数值型 `object` 的 `property`。

## doesNotDecreaseBy
- **类型:** `<T>(modifier: Function, object: T, property: string, change: number, message?: string) => void`

断言 `modifier` 不会将数值型 `object` 的 `property` 或 `modifier` 的返回值减少 `change`。

## decreasesButNotBy
- **类型:** `<T>(modifier: Function, object: T, property: string, change: number, message?: string) => void`

断言 `modifier` 不会将数值型 `object` 的 `property` 或 `modifier` 的返回值减少 `change`。

## ifError
- **类型:** `<T>(object: T, message?: string) => void`

断言 `object` 不是假值，如果它是真值则抛出异常。这是为了允许 chai 作为 Node 的 assert 类的替代品而添加的。

## isExtensible
- **类型:** `<T>(object: T, message?: string) => void`
- **别名:** `extensible`

断言 `object` 是可扩展的（可以添加新属性）。

## isNotExtensible
- **类型:** `<T>(object: T, message?: string) => void`
- **别名:** `notExtensible`

断言 `object` 是不可扩展的（不能添加新属性）。

## isSealed
- **类型:** `<T>(object: T, message?: string) => void`
- **别名:** `sealed`

断言 `object` 是密封的（不能添加新属性，且现有属性不能被删除）。

## isNotSealed
- **类型:** `<T>(object: T, message?: string) => void`
- **别名:** `notSealed`

断言 `object` 不是密封的（可以添加新属性，且现有属性可以被删除）。

## isFrozen
- **类型:** `<T>(object: T, message?: string) => void`
- **别名:** `frozen`

断言对象是冻结的（不能添加新属性，且现有属性不能被修改）。

## isNotFrozen
- **类型:** `<T>(object: T, message?: string) => void`
- **别名:** `notFrozen`

断言 `object` 不是冻结的（可以添加新属性，且现有属性可以被修改）。

## isEmpty
- **类型:** `<T>(target: T, message?: string) => void`
- **别名:** `empty`

断言 `target` 不包含任何值。对于数组和字符串，检查 length 属性。对于 Map 和 Set 实例，检查 size 属性。对于非函数对象，获取其自身可枚举字符串键的计数。

## isNotEmpty
- **类型:** `<T>(object: T, message?: string) => void`
- **别名:** `notEmpty`

断言 `target` 包含值。对于数组和字符串，检查 length 属性。对于 Map 和 Set 实例，检查 size 属性。对于非函数对象，获取其自身可枚举字符串键的计数。
