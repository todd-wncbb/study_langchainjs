# language_models/stream.ts — ChatModelStream 流式对象

## 文件概述

`stream.ts` 实现了 `ChatModelStream` 类及其配套的子流类（`TextContentStream`、`ToolCallsStream`、`ReasoningContentStream`、`UsageMetadataStream`）。这些类提供了一个**多路复用的流式接口**：同一个底层事件流可以通过不同的访问器（`.text`、`.toolCalls`、`.reasoning`、`.usage`）独立消费。

---

## 核心数据结构：ReplayBuffer（内部）

```typescript
class ReplayBuffer {
  private events: ChatModelStreamEvent[];
  private finished: boolean;
  private waiters: Array<() => void>;
  private error: Error | null;
}
```

**设计关键**：所有事件被缓存到数组中，永不删除。多个消费者（每个子流一个迭代器）都持有独立的游标（cursor），从各自位置读取，互不影响。当缓冲区有新事件时，唤醒等待的消费者。

这使得 `.text`、`.toolCalls`、`.reasoning` 可以同时、独立地迭代同一个流，而不会相互阻塞或丢失事件。

---

## TextContentStream

```typescript
class TextContentStream implements AsyncIterable<string>, PromiseLike<string>
```

| 访问方式 | 行为 |
|---------|------|
| `for await (const delta of stream.text)` | yield 每个增量文本片段 |
| `await stream.text` | 等待全部文本，返回完整字符串 |
| `for await (const full of stream.text.full)` | yield 每次 delta 后的累积文本 |

内部：过滤 `content-block-delta` 事件中 `delta.type === "text-delta"` 的部分。

---

## ToolCallsStream

```typescript
class ToolCallsStream 
  implements AsyncIterable<ContentBlock.Tools.ToolCall>, 
             PromiseLike<Array<ContentBlock.Tools.ToolCall>>
```

| 访问方式 | 行为 |
|---------|------|
| `for await (const call of stream.toolCalls)` | 每完成一个 tool call 就 yield 一次 |
| `await stream.toolCalls` | 等待所有 tool calls，返回数组 |
| `for await (const arr of stream.toolCalls.full)` | 每新增一个 tool call 时 yield 当前数组 |

内部：过滤 `content-block-finish` 事件中 `content.type === "tool_call"` 的部分。

---

## ReasoningContentStream

与 `TextContentStream` 接口相同，但针对推理内容（`type: "thinking"` 或 `type: "reasoning"` 块）。只读取第一个推理块，遇到非推理块后停止（推理先于正文这一约定）。

---

## UsageMetadataStream

```typescript
class UsageMetadataStream 
  implements AsyncIterable<UsageMetadata>, 
             PromiseLike<UsageMetadata | undefined>
```

收集所有 `usage`、`message-start`、`message-finish` 中的用量信息快照，`await` 返回最后一次（最终）的用量。

---

## ChatModelStream（主类）

```typescript
class ChatModelStream 
  implements AsyncIterable<ChatModelStreamEvent>, PromiseLike<AIMessage>
```

### 构造

```typescript
constructor(source: AsyncIterable<ChatModelStreamEvent>)
```

立即启动 `_consume(source)`（异步，不等待），将 source 的所有事件推入 `ReplayBuffer`。

### 访问方式

```typescript
const stream = model.streamV2(messages);

// 迭代原始事件
for await (const event of stream) { ... }

// 访问特定类型子流
for await (const token of stream.text) { ... }
for await (const call of stream.toolCalls) { ... }
for await (const thinking of stream.reasoning) { ... }
for await (const usage of stream.usage) { ... }

// 等待完整的 AIMessage
const message = await stream;
const message = await stream.output; // 等价
```

### `_assembleMessage(): Promise<AIMessage>`（内部）

遍历 ReplayBuffer 中所有事件，重建完整的 `AIMessage`：
- `message-start` → 记录 id、初始 usage
- `content-block-start` → 在 `contentBlocks[index]` 注册块
- `content-block-delta` → 调用 `applyDelta()` 更新对应块
- `content-block-finish` → 更新为最终状态
- `usage` / `message-finish` → 更新 usage、finishReason、metadata

最终创建 `AIMessage`，`response_metadata.output_version` 为 `"v1"`。

---

## applyDelta 函数（内部）

```typescript
function applyDelta(block: ContentBlock, delta: ContentBlockDelta): ContentBlock
```

根据 delta 类型分发：
- `text-delta` → 追加 text
- `reasoning-delta` → 追加 thinking/reasoning
- `data-delta` → 追加 data（base64）
- `block-delta` → 浅合并 fields

---

## 与其他文件的关系

| 文件 | 关系 |
|------|------|
| `language_models/event.ts` | 事件类型定义 |
| `language_models/chat_models.ts` | `streamV2()` 返回 `ChatModelStream` |
| `messages/ai.ts` | `_assembleMessage` 返回 `AIMessage` |
| `messages/content/index.ts` | `ContentBlock` 类型 |
| `messages/metadata.ts` | `UsageMetadata` |
