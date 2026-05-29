# event_source_parse.ts — Server-Sent Events 解析器

## 概述

`utils/event_source_parse.ts` 实现了 [Server-Sent Events (SSE)](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events) 协议的流式解析器，支持将 HTTP 流式响应（如 OpenAI 的 `text/event-stream` 格式）转换为可异步迭代的数据流。

该文件改编自 [fetch-event-source](https://github.com/gfortaine/fetch-event-source) 库（MIT 协议），并做了关键的"flush"机制扩展。

---

## 常量

```typescript
export const EventStreamContentType = "text/event-stream";
```

SSE 标准 Content-Type。

---

## 接口：`EventSourceMessage`

```typescript
export interface EventSourceMessage {
  id: string;      // 事件 ID
  event: string;   // 事件类型
  data: string;    // 事件数据
  retry?: number;  // 重连间隔（毫秒）
}
```

---

## 解析流水线

SSE 解析分三层，每层是一个转换函数：

```
ReadableStream<Uint8Array>
       ↓
  getBytes()      // 读取字节块
       ↓
  getLines()      // 按行分割
       ↓
 getMessages()    // 组装为 EventSourceMessage
```

---

### `getBytes(stream, onChunk)`

```typescript
export async function getBytes(
  stream: ReadableStream<Uint8Array> | AsyncIterable<any>,
  onChunk: (arr: Uint8Array, flush?: boolean) => void
)
```

从流中读取字节块：
- 支持 Web `ReadableStream` 和 Node.js 异步可迭代对象
- 流结束时调用 `onChunk(new Uint8Array(), true)`（flush = true），触发最后一条消息的处理

**Azure OpenAI 扩展**：Azure 的 SSE 流不以空行结束，原始解析器会丢失最后一条消息。flush 机制通过在流结束时主动触发解析，解决了这个问题（见 [issue #1299](https://github.com/langchain-ai/langchainjs/issues/1299)）。

---

### `getLines(onLine)`

```typescript
export function getLines(
  onLine: (line: Uint8Array, fieldLength: number, flush?: boolean) => void
)
```

返回一个字节块处理函数，内部维护行缓冲区（`buffer`）。

**解析逻辑**：
- 扫描字节直到找到 `\r`（0x0D）或 `\n`（0x0A）
- 同时记录第一个冒号（0x3A）的位置作为 `fieldLength`（字段名长度）
- 支持 CRLF（`\r\n`）行结束符（通过 `discardTrailingNewline` 标志跳过 `\r` 后的 `\n`）

内部使用 `const enum ControlChars` 定义控制字符常量（编译时内联为数字，零开销）。

---

### `getMessages(onMessage?, onId?, onRetry?)`

```typescript
export function getMessages(
  onMessage?: (msg: EventSourceMessage) => void,
  onId?: (id: string) => void,
  onRetry?: (retry: number) => void
)
```

返回一个行处理函数，实现 [SSE 规范](https://html.spec.whatwg.org/multipage/server-sent-events.html#event-stream-interpretation)：

- **空行**：事件结束，触发 `onMessage` 回调并重置消息
- `data: value`：追加到 `message.data`（多行 data 用 `\n` 连接）
- `event: value`：设置 `message.event`
- `id: value`：设置 `message.id`，同时调用 `onId`
- `retry: value`：解析为整数，设置 `message.retry`，同时调用 `onRetry`
- **flush**：如果当前消息非空，立即发送（处理流末尾没有空行的情况）

---

## 高层函数：`convertEventStreamToIterableReadableDataStream`

```typescript
export function convertEventStreamToIterableReadableDataStream(
  stream: ReadableStream,
  onMetadataEvent?: (e: unknown) => unknown
)
```

将 SSE 流转换为 `IterableReadableStream<string>`，只输出 `data` 内容（跳过 `event: error` 时抛出错误，`event: metadata` 时调用回调）。

返回的流可以直接 `for await...of` 迭代：

```typescript
const stream = convertEventStreamToIterableReadableDataStream(response.body);
for await (const data of stream) {
  console.log(JSON.parse(data));
}
```

---

## 与其他文件的关系

- **`utils/stream.ts`**：使用 `IterableReadableStream.fromReadableStream` 转换结果。
- **LLM 集成包**（如 `@langchain/openai`）：通过此模块解析 OpenAI/Azure 的流式响应。
