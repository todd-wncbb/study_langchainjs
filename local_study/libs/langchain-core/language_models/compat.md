# language_models/compat.ts — 旧/新流式协议适配器

## 文件概述

`compat.ts` 是新旧两套流式协议之间的**适配桥接层**。旧协议基于 `ChatGenerationChunk`（包含 `AIMessageChunk`），新协议基于 `ChatModelStreamEvent`（基于事件的内容块协议）。

`convertChunksToEvents` 函数将旧协议的 async generator 转换为新协议的 async generator，使尚未迁移到新协议的 provider 实现能透明地接入新的 `ChatModelStream`。

---

## `convertChunksToEvents(chunks, options?)`

```typescript
async function* convertChunksToEvents(
  chunks: AsyncIterable<ChatGenerationChunk>,
  options?: { signal?: AbortSignal }
): AsyncGenerator<ChatModelStreamEvent>
```

### 转换逻辑

**状态**：维护 `activeBlocks: Map<number, { type, accumulated }>` 跟踪所有活跃内容块。

**遍历每个 chunk，处理以下情况**：

1. **消息开始（第一个 chunk）**
   - 发出 `message-start` 事件
   - 如有 `usage_metadata` 则附带

2. **文本内容（`content` 为字符串）**
   - 若 block[0] 不存在 → 发出 `content-block-start`
   - 发出 `content-block-delta` (`text-delta`)
   - 内部累积文本

3. **数组内容（`content` 为 ContentBlock 数组）**
   - 按 `index` 分配到 activeBlocks
   - 新块 → `content-block-start`；已存在块 → `content-block-delta`

4. **Tool call chunks（`AIMessageChunk.tool_call_chunks`）**
   - 按 `index` 分配
   - 新 chunk → `content-block-start`（`type: "tool_call_chunk"`）
   - 累积 args，发出 `content-block-delta` (`block-delta`)

5. **音频（`additional_kwargs.audio`）**
   - 单独的音频流状态，追踪 id/mimeType/transcript
   - 数据增量 → `data-delta`；文字记录增量 → `block-delta`

6. **图像（`additional_kwargs.tool_outputs` 中的 `image_generation_call`）**
   - 新块 → `content-block-start`（去重处理）

7. **Usage 更新**
   - `AIMessageChunk.usage_metadata` 不为空时 → `usage` 事件
   - 累积式计算（每次 input_tokens + output_tokens + total_tokens）

**所有 chunks 处理完后**：
- 对所有 activeBlocks 发出 `content-block-finish`（调用 `finalizeContentBlock` 处理 tool_call_chunk → tool_call 转换）
- 发出 `message-finish`

---

## `finalizeContentBlock(block)`

```typescript
export function finalizeContentBlock(block: ContentBlock): ContentBlock
```

对 `tool_call_chunk` 类型：
- 解析 `args` 字符串为 JSON 对象
- 成功 → 转换为 `type: "tool_call"` 块
- 失败 → 转换为 `type: "invalid_tool_call"` 块（带错误信息）

---

## `contentBlockToDelta(block)` / `applyDeltaToBlock(block, delta)`（内部）

用于处理数组格式的消息内容时，把 ContentBlock 转为 delta 格式，或把 delta 应用到 accumulated 块上。

---

## 与其他文件的关系

| 文件 | 关系 |
|------|------|
| `language_models/event.ts` | 输出的 `ChatModelStreamEvent` 类型 |
| `language_models/chat_models.ts` | `_streamChatModelEvents` 默认调用此函数 |
| `language_models/stream.ts` | 消费此函数输出的事件流 |
| `outputs.ts` | 输入的 `ChatGenerationChunk` 类型 |
| `messages/content/index.ts` | `ContentBlock` 类型 |
