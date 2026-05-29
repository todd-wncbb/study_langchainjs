# async_caller.ts — 异步调用器（并发控制与重试机制）

## 概述

`async_caller.ts` 是 langchain-core 中用于对外部 API 进行受控异步调用的核心工具。它封装了两个关键能力：

1. **并发控制**：通过 `p-queue` 库限制同时进行的请求数量，防止并发爆炸。
2. **自动重试**：通过 `p-retry` 库在失败时进行指数退避重试，提升网络请求的鲁棒性。

几乎所有涉及 LLM 调用、Embedding 计算、向量数据库写入的组件都持有一个 `AsyncCaller` 实例。

---

## 核心接口与类型

### `STATUS_NO_RETRY`

```typescript
const STATUS_NO_RETRY = [400, 401, 402, 403, 404, 405, 406, 407, 409];
```

定义了**不应该重试**的 HTTP 状态码列表。这些状态码表示客户端错误（认证失败、权限不足、资源不存在等），重试没有意义。

---

### `defaultFailedAttemptHandler`

```typescript
const defaultFailedAttemptHandler = (error: unknown) => { ... }
```

默认的失败处理函数，它决定某次失败是否应该触发重试。逻辑如下：

- 如果错误是 `AbortError`（用户主动取消），**立即抛出**，不重试。
- 如果错误码是 `ECONNABORTED`（连接中止），**立即抛出**，不重试。
- 如果 HTTP 状态码在 `STATUS_NO_RETRY` 列表中，**立即抛出**，不重试。
- 如果错误是 `insufficient_quota`（配额耗尽），抛出专用 `InsufficientQuotaError`，不重试。
- 其他网络错误（超时、5xx 等），**允许重试**（直接返回不抛出）。

---

### `AsyncCallerParams` 接口

```typescript
export interface AsyncCallerParams {
  maxConcurrency?: number;  // 最大并发数，默认 Infinity
  maxRetries?: number;       // 最大重试次数，默认 6
  onFailedAttempt?: FailedAttemptHandler; // 自定义失败处理器
}
```

---

### `AsyncCallerCallOptions` 接口

```typescript
export interface AsyncCallerCallOptions {
  signal?: AbortSignal;
}
```

调用时可传入 `AbortSignal`，用于在外部取消正在等待的请求。

---

## 核心类：`AsyncCaller`

```typescript
export class AsyncCaller {
  protected maxConcurrency: AsyncCallerParams["maxConcurrency"];
  protected maxRetries: AsyncCallerParams["maxRetries"];
  protected onFailedAttempt: AsyncCallerParams["onFailedAttempt"];
  private queue: PQueue;
  ...
}
```

### 构造函数

```typescript
constructor(params: AsyncCallerParams) {
  this.maxConcurrency = params.maxConcurrency ?? Infinity;
  this.maxRetries = params.maxRetries ?? 6;
  this.onFailedAttempt = params.onFailedAttempt ?? defaultFailedAttemptHandler;
  const PQueue = ...;
  this.queue = new PQueue({ concurrency: this.maxConcurrency });
}
```

构造时创建 `p-queue` 实例，`concurrency` 参数控制并发上限。

---

### `call<A, T>(callable, ...args)` 方法

```typescript
async call<A extends any[], T extends (...args: A) => Promise<any>>(
  callable: T,
  ...args: Parameters<T>
): Promise<Awaited<ReturnType<T>>>
```

**工作原理**：
1. 将调用封装入 `this.queue.add()`，进入并发队列等待执行。
2. 内层用 `pRetry` 包裹，遇到失败时触发 `onFailedAttempt` 判断是否重试。
3. 重试间隔使用随机化指数退避（`randomize: true`），避免同时重试引发的惊群效应。

**关键设计**：
- `callable(...args).catch(error => { if (!(error instanceof Error)) throw new Error(error); throw error; })`
  确保捕获到的非 Error 对象也被包装成 Error，使 pRetry 能正确处理。

---

### `callWithOptions(options, callable, ...args)` 方法

```typescript
callWithOptions<A, T>(
  options: AsyncCallerCallOptions,
  callable: T,
  ...args: Parameters<T>
): Promise<Awaited<ReturnType<T>>>
```

比 `call` 多了 `AbortSignal` 支持。当 `signal` 触发时，通过 `Promise.race` 让调用提前以 abort 错误结束。

**注意**：注释中明确说明，此方法无法取消底层正在进行的请求，仅能取消"等待结果"这一层。若要真正取消底层请求，需将 `signal` 传入 `callable` 内部（如传给 `fetch`）。

---

### `fetch(...args)` 方法

```typescript
fetch(...args: Parameters<typeof fetch>): ReturnType<typeof fetch> {
  return this.call(() =>
    fetch(...args).then((res) => (res.ok ? res : Promise.reject(res)))
  );
}
```

对标准 `fetch` 的便捷封装，自动将非 2xx 响应转为 rejected Promise，触发重试机制。

---

## 设计思路

### 为什么需要并发控制？

LLM API 通常有速率限制（Rate Limit）。如果并发请求过多，会触发 429 错误。通过 `p-queue` 的 `concurrency` 参数，可以把实际并发请求数控制在安全范围内。

### 为什么需要指数退避重试？

网络抖动、服务端临时过载（5xx）等情况下，立即重试可能加剧问题。指数退避（每次失败后等待时间翻倍）让服务端有时间恢复，同时 `randomize: true` 避免多个客户端同时重试形成新的请求洪峰。

### 失败处理的三层决策

```
错误发生
  ├── 是 AbortError / ECONNABORTED？ → 立即抛出（不重试）
  ├── HTTP 状态码在 STATUS_NO_RETRY？ → 立即抛出（不重试）
  ├── insufficient_quota？ → 包装为 InsufficientQuotaError 抛出
  └── 其他（网络超时、5xx 等）→ 允许 pRetry 重试
```

---

## 与其他文件的关系

- **`utils/signal.ts`**：提供 `getAbortSignalError`，用于从 `AbortSignal` 中提取错误信息。
- **`embeddings.ts`**：`Embeddings` 抽象基类持有 `AsyncCaller` 实例，所有 Embedding 调用都通过它走并发控制。
- **`utils/tiktoken.ts`**：创建了一个模块级的 `AsyncCaller` 实例来远程获取 tiktoken 编码表。
- **`language_models/base.ts`**（间接）：所有 LLM/ChatModel 继承自 `BaseLangChain`，最终也使用 `AsyncCaller`。
