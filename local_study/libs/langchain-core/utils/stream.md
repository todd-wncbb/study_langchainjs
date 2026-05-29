# stream.ts — 流式数据处理工具集

## 概述

`utils/stream.ts` 是处理异步流的核心工具模块，提供了以下能力：

1. **`IterableReadableStream`**：使 Web `ReadableStream` 支持 `for await...of` 语法
2. **`concat`**：将流式数据片段（chunk）合并为完整响应
3. **`atee`**：将单个异步生成器"分叉"为多个独立消费者
4. **`AsyncGeneratorWithSetup`**：带初始化阶段的异步生成器包装器
5. **`pipeGeneratorWithSetup`**：在管道中串联带初始化的生成器

---

## 核心类：`IterableReadableStream<T>`

```typescript
export class IterableReadableStream<T>
  extends ReadableStream<T>
  implements IterableReadableStreamInterface<T>
```

### 设计动机

Web 标准的 `ReadableStream` 不支持 `for await...of`（在部分环境下），该类通过实现 `AsyncIterator` 协议（`next`、`return`、`throw`、`[Symbol.asyncIterator]`）弥补了这一缺陷。

### 关键方法

**`next(): Promise<IteratorResult<T>>`**
```typescript
async next(): Promise<IteratorResult<T>> {
  this.ensureReader();
  try {
    const result = await this.reader.read();
    if (result.done) {
      this.reader.releaseLock();  // 流关闭时释放锁
      return { done: true, value: undefined };
    }
    return { done: false, value: result.value };
  } catch (e) {
    this.reader.releaseLock();  // 出错时也要释放锁
    throw e;
  }
}
```

**`return(): Promise<IteratorResult<T>>`**

提前终止迭代时调用。先取消流（`reader.cancel()`），再释放锁，注意顺序：取消必须在释放锁之前发起，但 `await` 在释放锁之后，以避免死锁。

**`[Symbol.asyncDispose]()`**

支持 Node.js 22 的 `await using` 语法（资源自动释放）。

### 静态工厂方法

**`fromReadableStream<T>(stream)`**：从现有 `ReadableStream` 创建可迭代版本，通过 pump 循环将数据从原流搬运到新流。

**`fromAsyncGenerator<T>(generator)`**：从异步生成器创建 `IterableReadableStream`，通过 `pull` 机制按需拉取数据。

---

## 核心函数：`concat<T>(first: T, second: T): T`

这是流式聚合的核心函数，用于将流式响应的多个数据块（chunk）合并成完整的对象。

```typescript
export function concat<T extends Array<any> | string | number | Record<string, any> | any>(
  first: T,
  second: T
): T
```

### 合并规则

| 类型 | 合并方式 |
|------|---------|
| `Array` | `first.concat(second)` |
| `string` | `first + second` |
| `number` | `first + second` |
| 有 `.concat` 方法的对象 | `first.concat(second)`（如 `Uint8Array`） |
| 普通对象 `{}` | 深度合并（递归调用 `concat`） |

**对象深度合并示例**：
```typescript
concat(
  { content: "Hello", usage: { tokens: 5 } },
  { content: " World", usage: { tokens: 7 } }
)
// 结果：{ content: "Hello World", usage: { tokens: 12 } }
```

对象合并时，如果某个键的值不是数组，则递归调用 `concat`；如果是数组，则用第二个值覆盖。

### 在流式 LLM 响应中的应用

LLM 流式输出时，每次产出一个 `AIMessageChunk`。使用 `concat` 可以将所有 chunk 累积为最终的 `AIMessage`：

```typescript
let accumulated;
for await (const chunk of stream) {
  accumulated = accumulated ? concat(accumulated, chunk) : chunk;
}
```

---

## 函数：`atee<T>(iter, length?)`

```typescript
export function atee<T>(
  iter: AsyncGenerator<T>,
  length = 2
): AsyncGenerator<T>[]
```

将一个异步生成器"复制"成 `length` 个独立的生成器，每个都能独立消费全部数据。

**工作原理**：维护一组共享的 buffer 数组。当某个生成器的 buffer 为空时，从原生成器拉取一条数据并广播到所有 buffer；各生成器从自己的 buffer 消费数据，互不干扰。

**用途**：在需要同时将流数据发送到多个处理管道时使用（如同时写入日志和返回给用户）。

---

## 类：`AsyncGeneratorWithSetup<S, T, TReturn, TNext>`

```typescript
export class AsyncGeneratorWithSetup<S, T, TReturn, TNext>
  implements AsyncGenerator<T, TReturn, TNext>
```

该类解决了**流水线中异步初始化排序**的问题。

### 核心设计

```typescript
this.setup = new Promise((resolve, reject) => {
  void AsyncLocalStorageProviderSingleton.runWithConfig(..., async () => {
    this.firstResult = this.signal
      ? raceWithSignal(params.generator.next(), this.signal)
      : params.generator.next();
    if (params.startSetup) {
      this.firstResult.then(params.startSetup).then(resolve, reject);
    } else {
      this.firstResult.then(() => resolve(undefined), reject);
    }
  });
});
```

**关键机制**：
- 构造时立即发起第一次 `generator.next()` 调用（预取），并与 `startSetup` 回调串联。
- `setup` 是一个 Promise，会在第一个数据块可用后（通常意味着流已建立连接）才 resolve。
- 后续调用 `next()` 时，第一次直接返回已预取的结果，避免重复拉取。
- 每次 `next()` 都在 `AsyncLocalStorageProviderSingleton.runWithConfig` 中运行，确保上下文正确传播。

### `AbortSignal` 集成

如果传入了 `signal`，第一次读取使用 `raceWithSignal` 包裹，确保超时或取消信号能在第一个 chunk 到来之前生效。

---

## 函数：`pipeGeneratorWithSetup`

```typescript
export async function pipeGeneratorWithSetup<S, A, T, TReturn, TNext, U, UReturn, UNext>(
  to: (g: AsyncGenerator<T, TReturn, TNext>, s: S, ...args: A) => AsyncGenerator<U, UReturn, UNext>,
  generator: AsyncGenerator<T, TReturn, TNext>,
  startSetup: () => Promise<S>,
  signal: AbortSignal | undefined,
  ...args: A
)
```

将 `to` 函数应用于一个 `AsyncGeneratorWithSetup`，等待 setup 完成后返回 `{ output, setup }`。

---

## 与其他文件的关系

- **`types/_internal.ts`**：定义了 `IterableReadableStreamInterface`，被 `stream.ts` 实现。
- **`utils/signal.ts`**：提供 `raceWithSignal`，用于 AbortSignal 集成。
- **`singletons/index.ts`**：`AsyncLocalStorageProviderSingleton` 用于在 `AsyncGeneratorWithSetup.next()` 中传播上下文。
- **`runnables/base.ts`**（间接）：Runnable 的流式输出使用 `IterableReadableStream`。
- **`messages/base.ts`**（间接）：`BaseMessageChunk.concat()` 方法的设计与 `concat` 函数协同工作。
