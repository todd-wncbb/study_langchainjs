# transformers.ts — 消息列表转换工具

## 概述

`transformers.ts` 提供了三个用于处理消息列表的高阶函数：`filterMessages`、`mergeMessageRuns`、`trimMessages`。这些函数既可以直接调用（传入消息数组），也可以不传参数，返回 `Runnable<BaseMessage[], BaseMessage[]>` 以嵌入 LangChain Expression Language (LCEL) 链中。

---

## 类型定义

### `MessageUnion` / `MessageChunkUnion` / `MessageTypeOrClass`

```ts
export type MessageUnion =
  | typeof HumanMessage | typeof AIMessage | typeof SystemMessage
  | typeof ChatMessage | typeof FunctionMessage | typeof ToolMessage
  | typeof RemoveMessage;

export type MessageChunkUnion =
  | typeof HumanMessageChunk | typeof AIMessageChunk | typeof SystemMessageChunk
  | typeof FunctionMessageChunk | typeof ToolMessageChunk | typeof ChatMessageChunk
  | typeof RemoveMessage;

export type MessageTypeOrClass = MessageType | MessageUnion | MessageChunkUnion;
```

`MessageTypeOrClass` 允许在过滤/裁剪时同时接受字符串类型名（如 `"human"`）和类引用（如 `HumanMessage`），使 API 更灵活。

---

## `filterMessages`

按名称、类型、ID 过滤消息列表。

### 接口

```ts
export interface FilterMessagesFields {
  includeNames?: string[];    // 按 name 字段白名单过滤
  excludeNames?: string[];    // 按 name 字段黑名单过滤
  includeTypes?: MessageTypeOrClass[];  // 按类型白名单过滤
  excludeTypes?: MessageTypeOrClass[];  // 按类型黑名单过滤
  includeIds?: string[];      // 按 id 白名单过滤
  excludeIds?: string[];      // 按 id 黑名单过滤
}
```

### 使用示例

```ts
import { filterMessages, AIMessage, HumanMessage, SystemMessage } from "@langchain/core/messages";

const messages = [
  new SystemMessage("你是好助手"),
  new HumanMessage({ content: "你叫什么名字", id: "foo", name: "example_user" }),
  new AIMessage({ content: "我叫 steve-o", id: "bar", name: "example_assistant" }),
  new HumanMessage({ content: "你最喜欢什么颜色", id: "baz" }),
  new AIMessage({ content: "硅蓝色", id: "blah" }),
];

const result = filterMessages(messages, {
  includeNames: ["example_user", "example_assistant"],
  includeTypes: ["system"],
  excludeIds: ["bar"],
});
// 结果: [SystemMessage, HumanMessage(id="foo")]
// 逻辑: system 类型包含, example_user name 包含, bar id 排除
```

### 过滤逻辑

优先执行排除，再执行包含（未指定包含条件则默认全部包含）：

1. 在 `excludeNames` 中 → 跳过
2. 在 `excludeTypes` 中 → 跳过
3. 在 `excludeIds` 中 → 跳过
4. 未指定任何包含条件 → 保留
5. 在 `includeNames` 中 → 保留
6. 在 `includeTypes` 中 → 保留
7. 在 `includeIds` 中 → 保留

### Runnable 用法

```ts
// 返回 Runnable，可嵌入 LCEL 链
const filter = filterMessages({ includeTypes: ["human"] });
const chain = filter.pipe(model);
```

---

## `mergeMessageRuns`

将相邻的相同类型消息合并为单条消息。

### 合并规则

- `ToolMessage` **永不合并**（每条有独立的 `tool_call_id`）。
- 其他类型：相邻相同类型的消息调用 `concat` 合并。
- 若两条消息内容都是字符串，合并后用换行符 `\n` 连接。

### 使用示例

```ts
import { mergeMessageRuns } from "@langchain/core/messages";

const messages = [
  new SystemMessage("你是好助手"),
  new HumanMessage({ content: "你最喜欢的颜色", id: "foo" }),
  new HumanMessage({ content: "还有你最喜欢的食物", id: "bar" }),
  new AIMessage({
    content: "我最喜欢的颜色是",
    tool_calls: [{ name: "blah_tool", args: { x: 2 }, id: "123" }],
    id: "baz",
  }),
  new AIMessage({
    content: [{ type: "text", text: "我最喜欢的菜是千层面" }],
    tool_calls: [{ name: "blah_tool", args: { x: -10 }, id: "456" }],
    id: "blur",
  }),
];

const result = mergeMessageRuns(messages);
// 结果:
// [
//   SystemMessage("你是好助手"),
//   HumanMessage({ content: "你最喜欢的颜色\n还有你最喜欢的食物", id: "foo" }),
//   AIMessage({
//     content: [{ type: "text", text: "我最喜欢的颜色是" }, { type: "text", text: "我最喜欢的菜是千层面" }],
//     tool_calls: [{ name: "blah_tool", ... id: "123" }, { name: "blah_tool", ... id: "456" }],
//   }),
// ]
```

---

## `trimMessages`

按 token 数量裁剪消息列表，控制上下文窗口大小。

### 接口

```ts
export interface TrimMessagesFields {
  maxTokens: number;
  tokenCounter: ((messages: BaseMessage[]) => number)
    | ((messages: BaseMessage[]) => Promise<number>)
    | BaseLanguageModel;          // 支持 LLM 实例作为 token 计数器
  strategy?: "first" | "last";   // 保留前 N 或后 N tokens（默认 "last"）
  allowPartial?: boolean;         // 是否允许部分消息（按 block 或文本分割）
  endOn?: MessageTypeOrClass | MessageTypeOrClass[];  // 结果必须以此类型结尾
  startOn?: MessageTypeOrClass | MessageTypeOrClass[];  // 结果必须从此类型开始（仅 strategy="last"）
  includeSystem?: boolean;        // 是否始终保留索引 0 处的系统消息（仅 strategy="last"）
  textSplitter?: ((text: string) => string[])           // 自定义文本分割器（用于部分消息）
    | ((text: string) => Promise<string[]>)
    | _TextSplitterInterface;
}
```

### 策略说明

**`strategy: "last"`（默认）**：保留最新的 N 个 token。
- 内部将消息列表逆序，复用 `_firstMaxTokens` 逻辑，再逆序回来。
- `includeSystem: true` 时，单独保护首条系统消息不被裁剪。
- `startOn` 在裁剪后进一步修剪开头，确保以指定类型开始。

**`strategy: "first"`**：保留最早的 N 个 token。
- 从头开始，直到加入下一条消息后超出限制为止。
- `endOn` 在结果确定后进一步修剪末尾，确保以指定类型结尾。

**`allowPartial: true`**：
- 对于数组内容：逐个 block 尝试部分包含。
- 对于字符串内容：使用 `textSplitter`（默认按 `\n` 分割）尝试包含部分文本。

### 简要使用示例

```ts
import { trimMessages } from "@langchain/core/messages";

function countTokens(messages) {
  return messages.reduce((sum, m) => sum + m.content.length, 0);
}

// 保留最后 30 个 token，包含系统消息
const trimmed = await trimMessages(messages, {
  maxTokens: 30,
  tokenCounter: countTokens,
  strategy: "last",
  includeSystem: true,
});
```

---

## `_MSG_CHUNK_MAP`

内部映射表，连接 `MessageType` 与对应的消息类和消息块类：

```ts
const _MSG_CHUNK_MAP: Record<MessageType, { message: MessageUnion; messageChunk: MessageChunkUnion }> = {
  human:     { message: HumanMessage,    messageChunk: HumanMessageChunk },
  ai:        { message: AIMessage,       messageChunk: AIMessageChunk },
  system:    { message: SystemMessage,   messageChunk: SystemMessageChunk },
  developer: { message: SystemMessage,   messageChunk: SystemMessageChunk },  // 映射到 SystemMessage
  tool:      { message: ToolMessage,     messageChunk: ToolMessageChunk },
  function:  { message: FunctionMessage, messageChunk: FunctionMessageChunk },
  generic:   { message: ChatMessage,     messageChunk: ChatMessageChunk },
  remove:    { message: RemoveMessage,   messageChunk: RemoveMessage },
};
```

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|----------|------|
| `base.ts` | `BaseMessage`、`BaseMessageChunk`、`BaseMessageFields`、`isBaseMessageChunk` |
| `ai.ts` | `AIMessage`、`AIMessageChunk` |
| `human.ts`、`system.ts`、`chat.ts`、`function.ts`、`tool.ts` | 所有具体消息类 |
| `modifier.ts` | `RemoveMessage` |
| `message.ts` | `MessageType` |
| `utils.ts` | `convertToChunk` |
| `runnables/base.ts` | `RunnableLambda`（包装为 Runnable） |
| `language_models/base.ts` | `BaseLanguageModel`（作为 token 计数器） |
