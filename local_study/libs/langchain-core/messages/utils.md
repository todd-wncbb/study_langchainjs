# utils.ts — 消息工具函数集

## 概述

`utils.ts` 是 messages 模块的综合工具集，提供了消息的**序列化/反序列化**、**类型强制转换**、**字符串化**及**流式工具调用合并**等核心工具函数。这里也是几个重要类型工具（`$MergeObjects`、`$MergeDiscriminatedUnion`、`Constructor`）的定义之所在。

---

## 类型工具

### `Constructor<T>`

```ts
export type Constructor<T> = new (...args: unknown[]) => T;
```

用于多个 `concat` 方法中动态实例化子类（而非硬编码父类），确保子类扩展后 `concat` 仍返回正确类型。

---

### `$MergeObjects<T, U>`

深度合并两个对象类型，U 的定义优先于 T：

```ts
export type $MergeObjects<T, U> = ...
// 处理纯索引签名、递归对象合并
```

若 T 或 U 是纯索引签名类型（`Record<string, unknown>` 等），直接使用 U。否则对每个 key 递归合并。

---

### `$MergeDiscriminatedUnion<A, B, Key>`

合并两个以 `Key`（默认 `"type"`）为判别符的联合类型。对于同一判别符值，若 B 中有对应成员，则用 B 的成员覆盖/合并 A 的成员：

```ts
export type $MergeDiscriminatedUnion<A, B, Key = "type"> = {
  [T in A[Key] | B[Key]]: [Extract<B, Record<Key, T>>] extends [never]
    ? Extract<A, Record<Key, T>>          // B 没有此判别符 → 使用 A 的
    : [Extract<A, Record<Key, T>>] extends [never]
      ? Extract<B, Record<Key, T>>         // A 没有此判别符 → 使用 B 的
      : $MergeObjects<Extract<A, ...>, Extract<B, ...>>  // 两者都有 → 深度合并
}[A[Key] | B[Key]];
```

---

### `iife`

```ts
export const iife = <T>(fn: () => T) => fn();
```

立即执行函数的类型安全封装，用于在块中编写复杂的逻辑同时返回值（避免使用临时变量）。

---

## 消息强制转换

### `coerceMessageLikeToMessage(messageLike)`

将 `BaseMessageLike` 的多种形式统一转换为 `BaseMessage`：

```ts
export function coerceMessageLikeToMessage(messageLike: BaseMessageLike): BaseMessage {
  if (typeof messageLike === "string") {
    return new HumanMessage(messageLike);   // 字符串 → HumanMessage
  } else if (isBaseMessage(messageLike)) {
    return messageLike;                      // 已是 BaseMessage → 直接返回
  }
  if (Array.isArray(messageLike)) {
    const [type, content] = messageLike;
    return _constructMessageFromParams({ type, content });  // 元组形式
  } else if (_isMessageFieldWithRole(messageLike)) {
    const { role: type, ...rest } = messageLike;
    return _constructMessageFromParams({ ...rest, type });  // role 字段形式
  } else {
    return _constructMessageFromParams(messageLike);        // 带 type 字段的对象
  }
}
```

内部 `_constructMessageFromParams` 支持以下类型映射：

| 输入 type 值 | 输出类型 |
|-------------|----------|
| `"human"` / `"user"` | `HumanMessage` |
| `"ai"` / `"assistant"` | `AIMessage` |
| `"system"` | `SystemMessage` |
| `"developer"` | `SystemMessage`（带 `__openai_role__: "developer"`）|
| `"tool"` | `ToolMessage` |
| `"remove"` | `RemoveMessage` |
| `SerializedConstructor` | 根据 class 名映射 |

---

## 消息序列化与反序列化

### `mapStoredMessageToChatMessage(message)`

将 `StoredMessage`（持久化格式）还原为具体的 `BaseMessage` 实例。自动处理旧版 `StoredMessageV1` 格式（通过 `mapV1MessageToStoredMessage`）：

```ts
export function mapStoredMessageToChatMessage(message: StoredMessage) {
  const storedMessage = mapV1MessageToStoredMessage(message);
  switch (storedMessage.type) {
    case "human":   return new HumanMessage(storedMessage.data);
    case "ai":      return new AIMessage(storedMessage.data);
    case "system":  return new SystemMessage(storedMessage.data);
    case "function": return new FunctionMessage(storedMessage.data as FunctionMessageFields);
    case "tool":    return new ToolMessage(storedMessage.data as ToolMessageFields);
    case "generic": return new ChatMessage(storedMessage.data as ChatMessageFields);
    default: throw new Error(`Got unexpected type: ${storedMessage.type}`);
  }
}
```

### `mapStoredMessagesToChatMessages(messages)` / `mapChatMessagesToStoredMessages(messages)`

数组版本的序列化互转工具。

---

## 字符串化工具

### `getBufferString(messages, humanPrefix?, aiPrefix?)`

将消息列表转换为紧凑的可读字符串，用于内存/摘要类场景：

```ts
export function getBufferString(
  messages: BaseMessage[],
  humanPrefix = "Human",
  aiPrefix = "AI"
): string { ... }
```

输出示例：

```
Human: 今天天气怎么样？
AI: 让我查一下...[{"id":"call_001","name":"weather","args":{"city":"北京"}}]
Tool: 北京今天晴，26°C
AI: 北京今天天气很好，26摄氏度！
```

内部使用 `_contentBlockToString` 将多模态 block 转为简短占位符（`[image]`、`[audio]`、`[video]` 等），避免 base64 数据污染输出。

---

## 流式工具调用合并

### `collapseToolCallChunks(chunks)`

将 `ToolCallChunk[]` 按 `id`/`index` 分组，拼接 `args` 后尝试解析为完整的工具调用：

```ts
export function collapseToolCallChunks(chunks: ToolCallChunk[]): {
  tool_call_chunks: ToolCallChunk[];
  tool_calls: ToolCall[];
  invalid_tool_calls: InvalidToolCall[];
}
```

**分组逻辑**（优先级顺序）：
1. 有 `id` 且有 `index` → 两者都匹配才归为一组
2. 有 `id` 无 `index` → 只匹配 `id`
3. 有 `index` 无 `id` → 只匹配 `index`

**Raw input 特殊处理**：若 chunk 携带 `isCustomTool === true`（`RawInputToolCallChunk`），则不尝试 JSON 解析，直接将拼接结果作为 `{ input: joinedArgs }` 传入 `args`。

---

## 流式消息转换

### `convertToChunk(message)`

将完整的 `BaseMessage` 转换为对应的 `BaseMessageChunk`：

```ts
export function convertToChunk(message: BaseMessage) {
  const type = message._getType();
  if (type === "human") return new HumanMessageChunk({ ...message });
  if (type === "ai") {
    // 将 tool_calls 转换为 tool_call_chunks（args 序列化为字符串）
    let aiChunkFields = { ...message };
    if ("tool_calls" in aiChunkFields) {
      aiChunkFields = {
        ...aiChunkFields,
        tool_call_chunks: aiChunkFields.tool_calls?.map((tc) => ({
          ...tc,
          type: "tool_call_chunk",
          index: undefined,
          args: JSON.stringify(tc.args),
        })),
      };
    }
    return new AIMessageChunk({ ...aiChunkFields });
  }
  // ...其他类型
}
```

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|----------|------|
| `base.ts` | `BaseMessage`、`BaseMessageLike`、`StoredMessage`、`isBaseMessage`、`_isMessageFieldWithRole` |
| `ai.ts` | `AIMessage`、`AIMessageChunk`、`AIMessageChunkFields` |
| `human.ts` | `HumanMessage`、`HumanMessageChunk` |
| `system.ts` | `SystemMessage`、`SystemMessageChunk` |
| `tool.ts` | `ToolMessage`、`ToolCall`、`ToolCallChunk`、`InvalidToolCall` |
| `function.ts` | `FunctionMessage`、`FunctionMessageChunk` |
| `chat.ts` | `ChatMessage`、`ChatMessageChunk` |
| `modifier.ts` | `RemoveMessage` |
| `errors/index.ts` | `addLangChainErrorFields`（类型强制失败时的错误增强）|
| `tools/utils.ts` | `_isToolCall`（工具调用格式校验）|
| `utils/json.ts` | `parsePartialJson`（不完整 JSON 的容错解析）|
