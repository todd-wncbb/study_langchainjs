# singletons/callbacks.ts — 回调队列管理

## 概述

`singletons/callbacks.ts` 管理 LangChain 回调（Callbacks）的异步执行队列，提供了后台执行和前台等待两种模式。

---

## 队列初始化

```typescript
import PQueueMod from "p-queue";

let queue: PQueue;

function createQueue() {
  const PQueue = "default" in PQueueMod ? PQueueMod.default : PQueueMod;
  return new PQueue({
    autoStart: true,
    concurrency: 1,  // 串行执行，保证回调顺序
  });
}
```

使用 `p-queue` 创建并发度为 1 的串行队列，确保回调按顺序执行（避免并发写入日志等场景的竞争问题）。

---

## 函数：`consumeCallback<T>(promiseFn, wait)`

```typescript
export async function consumeCallback<T>(
  promiseFn: () => Promise<T> | T | void,
  wait: boolean
): Promise<void>
```

执行一个回调 Promise 函数，根据 `wait` 参数决定执行方式。

### `wait = true`（前台等待模式）

```typescript
await asyncLocalStorageInstance.run(undefined, async () => promiseFn());
```

在清空的 AsyncLocalStorage 上下文（`undefined`）中立即执行并等待 Promise 完成。

**清空上下文的原因**：回调执行不应属于任何父 Run 的上下文（回调是副作用，不是链中的节点）。通过 `run(undefined, ...)` 断开上下文继承，防止回调意外触发追踪。

### `wait = false`（后台队列模式）

```typescript
void queue.add(async () => {
  await asyncLocalStorageInstance.run(undefined, async () => promiseFn());
});
```

将回调加入后台队列，不等待执行完成就返回。同样在清空的上下文中执行。

**注意**：两种模式都直接调用 `getGlobalAsyncLocalStorageInstance()`（而不是通过 `AsyncLocalStorageProviderSingleton`），这是为了**避免循环依赖**——comments 中明确说明了这一点。

---

## 函数：`awaitAllCallbacks()`

```typescript
export async function awaitAllCallbacks(): Promise<void> {
  const defaultClient = getDefaultLangChainClientSingleton();
  await Promise.allSettled([
    typeof queue !== "undefined" ? queue.onIdle() : Promise.resolve(),
    defaultClient.awaitPendingTraceBatches(),
  ]);
}
```

等待所有待处理操作完成：
1. 等待回调队列清空（`queue.onIdle()`）
2. 等待 LangSmith 客户端的所有待发送追踪批次完成（`awaitPendingTraceBatches()`）

**使用场景**：在 serverless 函数或短期脚本的末尾调用，确保所有追踪数据都已发送，函数才能退出。

---

## 函数：`getQueue()`

```typescript
export function getQueue() {
  if (typeof queue === "undefined") {
    queue = createQueue();
  }
  return queue;
}
```

懒初始化并获取回调队列实例。

---

## 设计思路

### 为什么回调需要队列？

LangChain 的 callback 系统（onLLMStart、onLLMEnd 等）设计为**非阻塞**的——LLM 调用不需要等待回调处理完成。这使得追踪、日志等副作用不会影响主流程性能。

但如果同时有很多回调在并行执行，可能导致日志乱序、数据库连接耗尽等问题。串行队列（concurrency=1）确保回调顺序执行，避免这些问题。

### `wait` 参数的意义

不同的 callback handler 可能需要不同的等待策略：
- 追踪相关的回调：`wait=false`（后台异步发送）
- 某些需要及时处理的关键回调：`wait=true`

---

## 与其他文件的关系

- **`singletons/tracer.ts`**：`awaitAllCallbacks` 调用 `getDefaultLangChainClientSingleton` 等待追踪批次。
- **`singletons/async_local_storage/globals.ts`**：直接调用 `getGlobalAsyncLocalStorageInstance`（避免循环依赖）。
- **`callbacks/manager.ts`**（间接）：Callback manager 调用 `consumeCallback` 执行各类 callback handler。
