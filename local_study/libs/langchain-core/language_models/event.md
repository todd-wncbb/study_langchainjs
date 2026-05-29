# language_models/event.ts — Chat Model 流式事件协议

## 文件概述

`event.ts` 定义了 LangChain Chat Model 的**新一代流式事件协议**（stream protocol）。它描述了从模型开始响应到结束的完整生命周期，使用以内容块（content block）为中心的事件模型。

这个文件是纯类型定义文件，没有运行时代码，作用是为 `stream.ts`（实现）和 `compat.ts`（适配器）提供统一的类型契约。

---

## 设计原则

1. **显式的合并语义**：各种增量类型有明确的拼接规则（text-delta 追加文本，reasoning-delta 追加推理文本）。
2. **完整的生命周期**：每个可流式实体都有明确的 start/delta/finish 事件，消费方不需要推断边界。
3. **允许交错**：不同内容块的事件可以交错出现（如并行 tool calls）；唯一不变量是同一块的 start 先于 delta，delta 先于 finish。
4. **Provider 透传**：无法映射到标准类型的原生 provider 事件通过 `ProviderEvent` 转发，不会静默丢弃。

---

## 事件生命周期

```
MessageStart
  → ContentBlockStart(index=0, content=...)
    → ContentBlockDelta(index=0, delta={ type: "text-delta", text: "Hello" })
    → ContentBlockDelta(index=0, delta={ type: "text-delta", text: " world" })
  → ContentBlockFinish(index=0, content=...)
  → UsageUpdate(...)
→ MessageFinish(reason, usage?)
```

---

## 事件类型详解

### `MessageStartEvent`
```typescript
interface MessageStartEvent {
  event: "message-start";
  id?: string;        // provider 分配的消息 ID
  usage?: Partial<UsageMetadata>; // 部分 provider 在开始时报告 input token 数
}
```

### `MessageFinishEvent`
```typescript
interface MessageFinishEvent {
  event: "message-finish";
  reason?: FinishReason; // "stop" | "length" | "tool_use" | "content_filter"
  usage?: Partial<UsageMetadata>;
  responseMetadata?: Record<string, unknown>; // 模型名、响应 ID 等 provider 元数据
}
```

### `ContentBlockStartEvent`
```typescript
interface ContentBlockStartEvent {
  event: "content-block-start";
  index: number;       // 块的位置索引，用于标识同一块的后续 delta
  content: ContentBlock; // 块的初始状态
}
```

### 增量类型（`ContentBlockDelta`）

| 类型 | 触发场景 | 合并规则 |
|------|---------|---------|
| `TextDelta` | 文字 token | 追加到 `text` 字段 |
| `ReasoningDelta` | 推理/思维链 token | 追加到 `reasoning` / `thinking` 字段 |
| `DataDelta` | 多模态数据块（base64 流） | 追加到 `data` 字段 |
| `BlockDelta` | 通用字段更新（如 tool_call args） | 浅合并到内容块 |

```typescript
// 文字 token 示例
{ event: "content-block-delta", index: 0, delta: { type: "text-delta", text: " world" } }

// Tool call 参数快照
{ event: "content-block-delta", index: 1, 
  delta: { type: "block-delta", fields: { type: "tool_call_chunk", args: '{"q":"wea' } } }
```

### `ContentBlockFinishEvent`
```typescript
interface ContentBlockFinishEvent {
  event: "content-block-finish";
  index: number;
  content: ContentBlock; // 最终完整的内容块
}
```

### `UsageUpdateEvent`
```typescript
interface UsageUpdateEvent {
  event: "usage";
  usage: Partial<UsageMetadata>; // 当前快照（非增量），每次覆盖前值
}
```

### `ProviderEvent`
```typescript
interface ProviderEvent {
  event: "provider";
  provider: string; // "openai" | "anthropic" | "google" 等
  name: string;     // provider SDK 的原生事件名
  payload: unknown; // 原始事件数据
}
```

### `StreamErrorEvent`
```typescript
interface StreamErrorEvent {
  event: "error";
  message: string;
  code?: string;
}
```

---

## `ChatModelStreamEvent`（总联合类型）

```typescript
type ChatModelStreamEvent =
  | MessageStartEvent
  | MessageFinishEvent
  | ContentBlockStartEvent
  | ContentBlockDeltaEvent
  | ContentBlockFinishEvent
  | UsageUpdateEvent
  | ProviderEvent
  | StreamErrorEvent;
```

---

## 与其他文件的关系

| 文件 | 关系 |
|------|------|
| `language_models/stream.ts` | 实现基于此协议的 `ChatModelStream` 类 |
| `language_models/compat.ts` | 将旧 `ChatGenerationChunk` 流转换为此协议事件 |
| `language_models/chat_models.ts` | `_streamChatModelEvents` 产生此类型事件 |
| `messages/content/index.ts` | `ContentBlock`，事件中的内容块类型 |
| `messages/metadata.ts` | `UsageMetadata`，token 用量类型 |
