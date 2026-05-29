# iter.ts — 异步迭代器工具函数

**文件路径**: `libs/langchain-core/src/runnables/iter.ts`

## 概述

该文件提供了一组用于检测和消费各类迭代器（同步/异步、可迭代/迭代器）的工具函数，并解决了一个关键问题：**在异步迭代器中正确传播 `RunnableConfig`**（通过 `AsyncLocalStorage`）。

---

## 类型检测函数

### `isIterableIterator`

```typescript
export function isIterableIterator(
  thing: unknown
): thing is IterableIterator<unknown>
```

检测一个值是否为**可迭代迭代器**（同时实现 `[Symbol.iterator]` 和 `.next()`）。

**特殊处理**：刻意排除数组和 Set 等容器类型——它们虽然实现了 `[Symbol.iterator]`，但不实现 `.next()`（或者实现了不同语义的 `.next()`）。

---

### `isIterator`

```typescript
export const isIterator = (x: unknown): x is Iterator<unknown> =>
  x != null && typeof x === "object" && "next" in x && typeof x.next === "function";
```

更宽泛的迭代器检测，只需要有 `.next()` 方法即可，不要求实现 `[Symbol.iterator]`。

---

### `isAsyncIterable`

```typescript
export function isAsyncIterable(thing: unknown): thing is AsyncIterable<unknown>
```

检测是否实现了 `[Symbol.asyncIterator]`，适用于所有异步可迭代对象（如 `ReadableStream`、`AsyncGenerator`）。

---

### `isAsyncGenerator`

```typescript
export function isAsyncGenerator(x: unknown): x is AsyncGenerator
```

检测是否为异步生成器（拥有 `.next()` 方法的对象）。注意这里的检测较为宽泛，与 `isIterator` 逻辑相近，因为 TypeScript 的 `AsyncGenerator` 类型本质也是带 `.next()` 的对象。

---

## 消费函数

### `consumeAsyncGenerator`

```typescript
export async function consumeAsyncGenerator<T, TReturn>(
  generator: AsyncGenerator<T, TReturn>,
  onYield?: (value: T) => Promise<void> | void
): Promise<TReturn>
```

完整消费一个异步生成器，支持对每个 yield 值执行回调。

**特点**：
- 使用 `try/finally` 确保生成器最终被正确关闭（`generator.return?.(undefined)`）
- 返回生成器的最终返回值（`TReturn`，即 `done: true` 时的 `value`）
- 常用于需要"耗尽"生成器但只关心副作用（如日志记录）的场景

---

### `consumeIteratorInContext`（同步版）

```typescript
export function* consumeIteratorInContext<T>(
  context: Partial<RunnableConfig> | undefined,
  iter: IterableIterator<T>
): IterableIterator<T>
```

**关键函数**。在指定的 `RunnableConfig` 上下文中消费一个同步迭代器。

**工作原理**：每次调用 `iter.next()` 时，都通过 `AsyncLocalStorageProviderSingleton.runWithConfig()` 将配置注入到异步本地存储中，确保迭代器内部的代码能通过 `ensureConfig()` 隐式获取到正确的配置。

```typescript
// 伪代码展示核心逻辑
while (true) {
  const { value, done } = AsyncLocalStorageProviderSingleton.runWithConfig(
    pickRunnableConfigKeys(context),
    iter.next.bind(iter),  // 在配置上下文中调用 next()
    true  // synchronous = true
  );
  if (done) break;
  yield value;
}
```

**用途**：在 `RunnableLambda` 中处理用户函数返回同步生成器的情况，确保生成器内调用的下游 Runnable 能获取到正确的父配置。

---

### `consumeAsyncIterableInContext`（异步版）

```typescript
export async function* consumeAsyncIterableInContext<T>(
  context: Partial<RunnableConfig> | undefined,
  iter: AsyncIterable<T>
): AsyncIterableIterator<T>
```

与 `consumeIteratorInContext` 类似，但处理**异步可迭代对象**。

**工作原理**：将 `AsyncIterable` 转换为迭代器，每次 `await iterator.next()` 都在配置上下文中执行，保证异步生成器内部代码能访问到正确的 `RunnableConfig`。

**用途**：
1. 在 `RunnableLambda` 中处理用户函数返回异步生成器的情况
2. 在 `RunnableWithFallbacks` 流式回退中确保配置正确传播

---

## 设计要点：为什么需要 `runWithConfig`？

JavaScript 的 `AsyncLocalStorage`（Node.js）提供了类似线程本地存储的能力，但当代码执行穿越 `yield` 边界时，异步上下文可能丢失。

例如：
```typescript
const myLambda = RunnableLambda.from(async function*(input) {
  // 这里的代码在生成器内部执行
  // 如果没有 consumeAsyncIterableInContext，
  // 在 yield 之后调用其他 Runnable 可能找不到正确的配置
  yield "chunk1";
  const result = await someOtherRunnable.invoke(input); // 需要父配置！
  yield result;
});
```

`consumeAsyncIterableInContext` 通过在每次 `next()` 调用时重新设置异步本地存储上下文，解决了这个问题。
