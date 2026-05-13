# Vi API Reference (Vitest v1.6)

> `vi` 是一个工具类，包含许多有用的方法，用于辅助测试。

## 目录

- [Mocking Modules](#mocking-modules)
- [Mocking Functions and Objects](#mocking-functions-and-objects)
- [Fake Timers](#fake-timers)
- [Miscellaneous](#miscellaneous)

---

## Mocking Modules

### vi.mock

- **Type**: `(path: string, factory?: (importOriginal: () => unknown) => unknown) => void`

Mock 一个模块。当 `vi.mock` 被调用时，它会拦截对该模块的所有 import 调用。

```ts
vi.mock('./path/to/module.js', async (importOriginal) => {
  const mod = await importOriginal()
  return {
    ...mod,
    namedExport: vi.fn(),
  }
})
```

**WARNING**:
- `vi.mock` 会被提升到**文件顶部**执行
- factory 中不能使用外部定义的变量
- 如果需要使用外部变量，可以用 `vi.doMock` 或 `vi.hoisted`

Mock 默认导出时需要提供 `default` key：

```ts
vi.mock('./path/to/module.js', () => {
  return {
    default: { myDefaultKey: vi.fn() },
    namedExport: vi.fn(),
  }
})
```

`__mocks__` 目录结构示例：

```
- __mocks__
  - axios.js
- src
  __mocks__
    - increment.js
  - increment.js
- tests
  - increment.test.js
```

### vi.doMock

- **Type**: `(path: string, factory?: (importOriginal: () => unknown) => unknown) => void`

与 `vi.mock` 相同，但**不会**被提升到文件顶部。可在 factory 中引用全局变量。仅对之后 `import()` 生效。

```ts
beforeEach(() => {
  vi.doMock('./increment.js', () => ({ increment: () => ++mockedIncrement }))
})
```

### vi.mocked

- **Type**: `<T>(obj: T, deep?: boolean) => MaybeMockedDeep<T>`
- **Type**: `<T>(obj: T, options?: { partial?: boolean; deep?: boolean }) => MaybePartiallyMockedDeep<T>`

TypeScript 类型辅助，返回传入的对象。`partial: true` 时返回 `Partial<T>`。

```ts
vi.mocked(example.calc).mockReturnValue(10)
```

### vi.importActual

- **Type**: `<T>(path: string) => Promise<T>`

导入模块的真实实现（绕过 mock）。

```ts
vi.mock('./example.js', async () => {
  const axios = await vi.importActual('./example.js')
  return { ...axios, get: vi.fn() }
})
```

### vi.importMock

- **Type**: `<T>(path: string) => Promise<MaybeMockedDeep<T>>`

导入模块的所有属性（包括嵌套）都被 mock。

### vi.unmock

- **Type**: `(path: string) => void`

从 mock 注册表中移除模块。调用会被提升到文件顶部。

### vi.doUnmock

- **Type**: `(path: string) => void`

与 `vi.unmock` 相同，但不会被提升。之后的 `import()` 会返回原始模块。

### vi.resetModules

- **Type**: `() => Vitest`

重置模块注册表（清除所有模块缓存）。注意：顶层的 import 不会被重新评估，需要使用动态 `import()`。

```ts
beforeEach(() => {
  vi.resetModules()
})
```

### vi.dynamicImportSettled

等待所有动态 import 加载完成。

```ts
renderComponent()
await vi.dynamicImportSettled()
```

---

## Mocking Functions and Objects

### vi.fn

- **Type**: `(fn?: Function) => Mock`

创建函数的 spy。未传参时返回 `undefined`。

```ts
const fn = vi.fn()
fn(1) // undefined
fn.mockReturnValue(5)
fn(1) // 5
```

### vi.isMockFunction

- **Type**: `(fn: Function) => boolean`

判断是否为 mock 函数。

### vi.clearAllMocks

调用所有 spy 的 `.mockClear()`，清除调用历史但保留实现。

### vi.resetAllMocks

调用所有 spy 的 `.mockReset()`，清除历史并将实现重置为空函数。

### vi.restoreAllMocks

调用所有 spy 的 `.mockRestore()`，恢复原始实现（恢复 object descriptor，之后无法再修改）。

```ts
vi.restoreAllMocks()
```

### vi.spyOn

- **Type**: `(obj: object, method: string | symbol) => Mock`

监听对象的某个方法。

```ts
const spy = vi.spyOn(cart, 'getApples').mockReturnValue(10)
```

### vi.stubEnv

- **Type**: `(name: string, value: string) => Vitest`

修改环境变量（同时影响 `process.env` 和 `import.meta.env`）。可通过 `vi.unstubAllEnvs()` 恢复。

```ts
vi.stubEnv('NODE_ENV', 'production')
```

### vi.unstubAllEnvs

- **Type**: `() => Vitest`

恢复所有 `vi.stubEnv` 修改的环境变量。

```ts
vi.stubEnv('NODE_ENV', 'production')
vi.unstubAllEnvs()
// process.env.NODE_ENV === 'development'
```

### vi.stubGlobal

- **Type**: `(name: string | number | symbol, value: unknown) => Vitest`

修改全局变量。可通过 `vi.unstubAllGlobals()` 恢复。

```ts
vi.stubGlobal('innerWidth', 100)
globalThis.innerWidth === 100
```

### vi.unstubAllGlobals

- **Type**: `() => Vitest`

恢复所有被 `vi.stubGlobal` 修改的全局变量。首次调用时 Vitest 会记住原始值。

```ts
vi.stubGlobal('IntersectionObserver', Mock)
vi.unstubAllGlobals()
// globalThis.IntersectionObserver === undefined
```

### vi.hoisted

- **Type**: `<T>(factory: () => T) => T`

在 import 之前执行副作用。返回 factory 的返回值，可用于 `vi.mock` factory。

```ts
const { mockedMethod } = vi.hoisted(() => {
  return { mockedMethod: vi.fn() }
})
vi.mock('./path/to/module.js', () => {
  return { originalMethod: mockedMethod }
})
```

### vi.setConfig

- **Type**: `RuntimeConfig`

更新当前测试文件的配置。

```ts
vi.setConfig({
  testTimeout: 10_000,
  hookTimeout: 10_000,
})
```

### vi.resetConfig

- **Type**: `RuntimeConfig`

将 config 重置为原始状态。

---

## Fake Timers

### vi.useFakeTimers

- **Type**: `(config?: FakeTimerInstallOpts) => Vitest`

启用 fake timers，拦截 `setTimeout`、`setInterval`、`clearTimeout`、`clearInterval`、`setImmediate`、`clearImmediate`、`Date` 等。基于 `@sinonjs/fake-timers`。

```ts
vi.useFakeTimers()
```

自 `0.35.0` 起不再自动 mock `process.nextTick`，可通过 `toFake` 手动启用：

```ts
vi.useFakeTimers({ toFake: ['nextTick'] })
```

### vi.useRealTimers

- **Type**: `() => Vitest`

恢复为真实定时器。

### vi.isFakeTimers

- **Type**: `() => boolean`

`0.34.5+` 检查是否正在使用 fake timers。

### vi.advanceTimersByTime

- **Type**: `(ms: number) => Vitest`

快进指定毫秒数，触发期间的定时器。

### vi.advanceTimersByTimeAsync

- **Type**: `(ms: number) => Promise<Vitest>`

异步版 `advanceTimersByTime`，会处理异步定时器。

### vi.advanceTimersToNextTimer

- **Type**: `() => Vitest`

触发下一个定时器。

### vi.advanceTimersToNextTimerAsync

- **Type**: `() => Promise<Vitest>`

异步版 `advanceTimersToNextTimer`。

### vi.getTimerCount

- **Type**: `() => number`

获取等待中的定时器数量。

### vi.clearAllTimers

移除所有已调度的定时器。

### vi.getMockedSystemTime

- **Type**: `() => Date | null`

返回通过 `setSystemTime` 设置的 mock 日期。未设置时返回 `null`。

### vi.getRealSystemTime

- **Type**: `() => number`

获取真实的系统时间（毫秒）。

### vi.runAllTicks

执行所有微任务（microtask）。

### vi.runAllTimers

执行所有定时器直到队列为空（无限 interval 会在 10000 次后报错，可通过 `fakeTimers.loopLimit` 配置）。

### vi.runAllTimersAsync

- **Type**: `() => Promise<Vitest>`

异步版 `runAllTimers`。

### vi.runOnlyPendingTimers

- **Type**: `() => Vitest`

执行调用后创建的定时器（不会触发调用期间创建的定时器）。

### vi.runOnlyPendingTimersAsync

- **Type**: `() => Promise<Vitest>`

异步版 `runOnlyPendingTimers`。

### vi.setSystemTime

- **Type**: `(date: string | number | Date) => void`

模拟修改系统时钟。已启用 fake timers 时影响 `Date`、`hrtime`、`performance.now` 等。

```ts
vi.setSystemTime(new Date(1998, 11, 19))
```

---

## Miscellaneous

### vi.waitFor

- **Type**: `<T>(callback: WaitForCallback<T>, options?: number | WaitForOptions) => Promise<T>`

等待直到断言通过（重试直到 callback 不抛出异常）。

```ts
await vi.waitFor(
  () => { if (!server.isReady) throw new Error('Server not started') },
  { timeout: 500, interval: 20 }
)
```

也支持异步 callback：

```ts
const element = await vi.waitFor(async () => {
  const el = await getDOMElementAsync()
  expect(el).toBeTruthy()
  return el
}, { timeout: 500, interval: 20 })
```

如果启用了 `vi.useFakeTimers`，`vi.waitFor` 会在每次检查时自动调用 `vi.advanceTimersByTime(interval)`。

### vi.waitUntil

- **Type**: `<T>(callback: WaitUntilCallback<T>, options?: number | WaitUntilOptions) => Promise<T>`

`0.34.5+`。与 `vi.waitFor` 类似，但 callback 抛异常时立即中断并报错。callback 返回 falsy 值会继续重试，返回 truthy 值时结束等待。

```ts
const element = await vi.waitUntil(
  () => document.querySelector('.element'),
  { timeout: 500, interval: 20 }
)
```
