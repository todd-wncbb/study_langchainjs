# base.ts — 消息基础层

## 概述

`base.ts` 是整个 messages 模块的核心基础文件，定义了所有消息类型的公共抽象基类（`BaseMessage` 与 `BaseMessageChunk`）、核心数据类型（`MessageContent`、`StoredMessage`）、以及在流式合并场景中不可或缺的工具函数（`mergeContent`、`_mergeDicts`、`_mergeLists`、`_mergeObj`）。

整个模块的所有具体消息类（`AIMessage`、`HumanMessage` 等）都以此文件为根基向上扩展。

---

## 核心类型与接口

### `MessageContent`

```ts
export type MessageContent = string | Array<ContentBlock>;
```

消息内容的两种形式：
- **字符串**：最常见的纯文本内容。
- **ContentBlock 数组**：多模态内容（图片、音频、工具调用等）。

---

### `StoredMessageData` / `StoredMessage` / `StoredMessageV1`

用于序列化/反序列化持久化场景：

```ts
export interface StoredMessageData {
  content: string;
  role: string | undefined;
  name: string | undefined;
  tool_call_id: string | undefined;
  additional_kwargs?: Record<string, any>;
  response_metadata?: Record<string, any>;
  id?: string;
}

export interface StoredMessage {
  type: string;
  data: StoredMessageData;
}

export interface StoredMessageV1 {
  type: string;
  role: string | undefined;
  text: string;
}
```

`StoredMessageV1` 是旧版格式，`utils.ts` 中的 `mapV1MessageToStoredMessage` 负责向新版迁移。

---

### `FunctionCall` / `OpenAIToolCall`

```ts
export interface FunctionCall {
  arguments: string;  // JSON 序列化的参数
  name: string;
}

export type OpenAIToolCall = {
  id: string;
  function: FunctionCall;
  type: "function";
  index?: number;
};
```

两者均被标记为 `@deprecated`，现代实现应使用 `AIMessage.tool_calls`。

---

### `BaseMessageFields`

构造函数参数的类型：

```ts
export type BaseMessageFields<
  TStructure extends MessageStructure = MessageStructure,
  TRole extends MessageType = MessageType,
> = Pick<Message, "id" | "name"> & {
  content?: $InferMessageContent<TStructure, TRole>;
  contentBlocks?: Array<ContentBlock.Standard>;
  additional_kwargs?: { ... };
  response_metadata?: Partial<$InferResponseMetadata<TStructure, TRole>>;
};
```

当同时提供 `contentBlocks` 但未提供 `content` 时，构造函数会将 `contentBlocks` 用作 `content` 并在 `response_metadata` 中写入 `output_version: "v1"`。

---

## 核心类分析

### `BaseMessage<TStructure, TRole>`

所有消息类的抽象基类，继承自 `Serializable`，实现 `Message<TStructure, TRole>`。

#### 主要字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `type` | `TRole`（抽象） | 消息角色，如 `"ai"` / `"human"` |
| `id` | `string \| undefined` | 唯一标识符 |
| `name` | `string \| undefined` | 参与者名称 |
| `content` | `$InferMessageContent<TStructure, TRole>` | 消息内容 |
| `additional_kwargs` | `Record<string, any>` | 扩展字段（已废弃） |
| `response_metadata` | `Record<string, any>` | 响应元数据（token 数、logprobs 等） |

#### 构造逻辑

```ts
constructor(arg: MessageContent | BaseMessageFields<TStructure, TRole>) {
  // 字符串/数组 -> 包装为 { content: arg }
  const fields = typeof arg === "string" || Array.isArray(arg)
    ? { content: arg }
    : arg;

  // 优先级：contentBlocks > content > []
  if (fields.content === undefined && fields.contentBlocks !== undefined) {
    this.content = fields.contentBlocks;
    this.response_metadata = { output_version: "v1", ...fields.response_metadata };
  } else if (fields.content !== undefined) {
    this.content = fields.content;
    this.response_metadata = fields.response_metadata;
  } else {
    this.content = [];
    this.response_metadata = fields.response_metadata;
  }
}
```

#### `text` getter

提取纯文本内容（忽略非文本 block）：

```ts
get text(): string {
  if (typeof this.content === "string") return this.content;
  if (!Array.isArray(this.content)) return "";
  return this.content
    .map((c) => {
      if (typeof c === "string") return c;
      if (c.type === "text") return c.text;
      return "";
    })
    .join("");
}
```

#### `contentBlocks` getter — 懒解析机制

这是整个 messages 模块最关键的设计之一。`contentBlocks` 是一个**懒解析 getter**，它在访问时才将底层 `content`（可能是字符串、旧格式 Anthropic block、OpenAI block 或 data content block）统一转换为标准化的 `ContentBlock.Standard` 数组：

```ts
get contentBlocks(): Array<ContentBlock.Standard> {
  // 1. 将字符串内容转为单块数组
  const blocks: Array<ContentBlock> =
    typeof this.content === "string"
      ? [{ type: "text", text: this.content }]
      : this.content;

  // 2. 按顺序依次应用三个 translator（管道式）
  const parsingSteps = [
    convertToV1FromDataContent,          // data content blocks（旧格式）
    convertToV1FromChatCompletionsInput, // OpenAI Chat Completions 格式
    convertToV1FromAnthropicInput,       // Anthropic 格式
  ];
  const parsedBlocks = parsingSteps.reduce(
    (blocks, step) => step(blocks),
    blocks
  );
  return parsedBlocks as Array<ContentBlock.Standard>;
}
```

**设计意图**：
- `BaseMessage` 中的 `contentBlocks` 是通用的兜底解析，负责处理"没有 provider 标记"时的内容。
- `AIMessage` 重写了此 getter，在有 `output_version: "v1"` 时直接返回已是标准格式的 `content`，或根据 `model_provider` 分发给对应的专用 translator。
- 此 getter 每次调用都会重新计算（非缓存），设计上偏向正确性而非性能。

---

### `BaseMessageChunk<TStructure, TRole>`

继承自 `BaseMessage`，抽象类，代表流式响应中的单个"块"。

```ts
export abstract class BaseMessageChunk<TStructure, TRole> extends BaseMessage<TStructure, TRole> {
  abstract concat(chunk: BaseMessageChunk): BaseMessageChunk<TStructure, TRole>;
}
```

各具体消息类（`HumanMessageChunk`、`AIMessageChunk` 等）实现 `concat` 方法，将连续的块合并为完整消息。

---

## 工具函数

### `mergeContent(firstContent, secondContent)`

智能合并两段 `MessageContent`，处理以下场景：
- 字符串 + 字符串 → 拼接字符串
- 字符串 + 空数组 → 返回字符串
- 字符串 + 含 data block 的数组 → 包装为 `[{ type: "text", ... }, ...secondContent]`
- 数组 + 数组 → 调用 `_mergeLists` 智能合并（相同 index/id 的块合并）

---

### `_mergeDicts(left, right, options?)`

递归合并两个字典，用于合并 `additional_kwargs`、`response_metadata` 等：

- 字符串值：拼接（但 `type`、`id`、`name` 等特殊键除外）
- 数字值：相加（`ignoreKeys` 中的键保持原值）
- 对象值：递归合并
- 数组值：调用 `_mergeLists`

**`ignoreKeys`**（默认 `DEFAULT_MERGE_IGNORE_KEYS = ["index", "created", "timestamp"]`）中的键在合并时保持左侧原值，不累加。

---

### `_mergeLists(left, right, options?)`

合并两个 `ContentBlock[]`，通过 `_findMergeTarget` 查找匹配目标：

1. 两者都有 `index` → 以 `index`（及可选 `id`）匹配
2. 两者都无 `index` 但都有 `id` → 以 `id` 匹配
3. 否则 → 追加

匹配到的块递归调用 `_mergeDicts` 合并，未匹配的块追加到结果末尾。空文本块（`text === ""`）会被跳过。

---

### `_mergeObj<T>(left, right, options?)`

通用合并函数，根据运行时类型分发：
- 字符串 → 拼接
- 数组 → `_mergeLists`
- 对象 → `_mergeDicts`
- 相等值 → 直接返回

---

### `_mergeStatus(left?, right?)`

```ts
export function _mergeStatus(left?, right?): "success" | "error" | undefined {
  if (left === "error" || right === "error") return "error";
  return "success";
}
```

只要有一方为 `"error"` 就返回 `"error"`，否则返回 `"success"`。用于 `ToolMessageChunk.concat`。

---

## `BaseMessageLike`

用于宽松的消息输入类型，支持以下多种形式：

```ts
export type BaseMessageLike =
  | BaseMessage
  | MessageFieldWithRole               // { role: string, content: MessageContent }
  | [MessageType, MessageContent]      // 元组形式
  | string                             // 纯字符串
  | ({ type: MessageType } & BaseMessageFields & Record<string, unknown>)
  | SerializedConstructor;
```

`utils.ts` 中的 `coerceMessageLikeToMessage` 负责将任意 `BaseMessageLike` 转换为具体的 `BaseMessage`。

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|----------|------|
| `content/index.ts` | `ContentBlock` 类型 |
| `content/data.ts` | `isDataContentBlock` 检测旧格式 |
| `block_translators/anthropic.ts` | `convertToV1FromAnthropicInput` |
| `block_translators/openai.ts` | `convertToV1FromChatCompletionsInput` |
| `block_translators/data.ts` | `convertToV1FromDataContent` |
| `message.ts` | `MessageStructure`、`MessageType`、`Message` 接口及推导工具类型 |
| `format.ts` | `convertToFormattedString`（`toFormattedString` 方法） |
| `load/serializable.ts` | `Serializable`（序列化基类） |

所有具体消息类文件（`ai.ts`、`human.ts`、`system.ts`、`tool.ts`、`function.ts`、`chat.ts`、`modifier.ts`）均从 `base.ts` 导入 `BaseMessage` 和 `BaseMessageChunk`。
