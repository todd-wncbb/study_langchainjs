# signal.ts — AbortSignal 工具函数

## 概述

`utils/signal.ts` 提供了与 `AbortSignal`（用于取消异步操作）配合使用的工具函数。

---

## 函数：`raceWithSignal<T>(promise, signal?): Promise<T>`

```typescript
export async function raceWithSignal<T>(
  promise: Promise<T>,
  signal?: AbortSignal
): Promise<T>
```

让一个 Promise 与 AbortSignal 竞争：
- 如果 Promise 先完成，正常返回结果。
- 如果 signal 先触发 abort，立即 reject，错误来自 `getAbortSignalError(signal)`。

**实现细节**：

```typescript
return Promise.race([
  promise.catch<T>((err) => {
    if (!signal?.aborted) {
      throw err;  // signal 未触发时，正常传播错误
    } else {
      return undefined as T;  // signal 已触发时，静默忽略 promise 的错误
    }
  }),
  new Promise<never>((_, reject) => {
    listener = () => { reject(getAbortSignalError(signal)); };
    signal.addEventListener("abort", listener, { once: true });
    // 在 Promise 内部检测已经 aborted 的情况，避免竞态
    if (signal.aborted) {
      reject(getAbortSignalError(signal));
    }
  }),
]).finally(() => signal.removeEventListener("abort", listener));
```

**设计要点**：
- `promise.catch` 中对 `signal.aborted` 的检测：防止在 signal 已触发后，原 promise 的 reject 传播（两路 race 可能几乎同时发生）。
- 在 Promise 构造器**内部**检测 `signal.aborted`：避免在 `addEventListener` 之前 signal 就已 abort 的竞态条件。
- `finally` 清理事件监听器，防止内存泄漏。

---

## 函数：`getAbortSignalError(signal?): Error`

```typescript
export function getAbortSignalError(signal?: AbortSignal): Error
```

从 `AbortSignal` 中提取错误对象。

**处理逻辑**：
1. 如果 `signal.reason` 是 `Error` 实例，直接返回。
2. 如果 `signal.reason` 是字符串，包装为 `new Error(reason)`。
3. 其他情况，返回 `new Error("Aborted")`。

**为什么需要这个函数**：`AbortSignal.reason` 的类型是 `any`，可以是任意值（`new AbortController().abort("timeout")` 会将 reason 设为字符串）。此函数确保总是返回一个规范的 `Error` 对象。

---

## 设计思路

`AbortSignal` 是浏览器和 Node.js 都支持的取消机制。LangChain 在以下场景使用它：
- 用户关闭页面时取消正在进行的 LLM 调用
- 设置超时时间
- 链式取消（取消父操作时自动取消所有子操作）

`raceWithSignal` 是这种取消机制的核心适配层，使任意 Promise 都能响应 AbortSignal。

---

## 与其他文件的关系

- **`utils/async_caller.ts`**：`callWithOptions` 使用 `getAbortSignalError`，`fetchAndConcatWithSignal` 使用 `raceWithSignal`。
- **`utils/stream.ts`**：`AsyncGeneratorWithSetup` 使用 `raceWithSignal` 确保首个 chunk 获取可被取消。
- **`runnables/base.ts`**（间接）：Runnable 的 invoke/stream 方法接受带 signal 的 config，最终通过此模块处理。
