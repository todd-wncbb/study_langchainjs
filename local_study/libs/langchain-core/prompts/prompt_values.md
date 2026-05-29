# prompt_values.ts — 提示值类型体系

## 文件概述

**文件路径**：`libs/langchain-core/src/prompt_values.ts`

该文件定义了**提示值（Prompt Value）**的类型体系。提示值是提示模板格式化后的输出对象，作为提示模板和 LLM 之间的统一数据契约。无论是纯文本提示、聊天消息列表，还是图片 URL，都被包装为统一接口，LLM 可以按需转换为所需格式。

---

## 核心概念

在 LangChain 的设计中，提示模板的输出不直接是字符串或消息列表，而是一个**提示值对象**。这个对象提供两种转换方式：
- `toString()`：转换为字符串（用于文本模型）
- `toChatMessages()`：转换为消息数组（用于聊天模型）

这种设计使得同一个提示可以同时适配文本模型和聊天模型。

---

## 接口层

### `BasePromptValueInterface`

```typescript
export interface BasePromptValueInterface extends Serializable {
  toString(): string;
  toChatMessages(): BaseMessage[];
}
```

**作用**：所有提示值的基础接口，定义两种输出转换方法。

### `StringPromptValueInterface`

```typescript
export interface StringPromptValueInterface extends BasePromptValueInterface {
  value: string;
}
```

**扩展**：增加 `value` 属性，直接访问原始字符串。

### `ChatPromptValueInterface`

```typescript
export interface ChatPromptValueInterface extends BasePromptValueInterface {
  messages: BaseMessage[];
}
```

**扩展**：增加 `messages` 属性，直接访问消息数组。

---

## 抽象基类

### `BasePromptValue`

```typescript
export abstract class BasePromptValue
  extends Serializable
  implements BasePromptValueInterface
{
  abstract toString(): string;
  abstract toChatMessages(): BaseMessage[];
}
```

**继承关系**：继承自 `Serializable`（LangChain 的序列化基类），两个抽象方法由具体子类实现。

---

## 具体类

### `StringPromptValue`

```typescript
export class StringPromptValue
  extends BasePromptValue
  implements StringPromptValueInterface
{
  static lc_name(): string { return "StringPromptValue"; }
  lc_namespace = ["langchain_core", "prompt_values"];
  lc_serializable = true;
  
  value: string;
  
  constructor(value: string) {
    super({ value });
    this.value = value;
  }
  
  toString() { return this.value; }
  
  toChatMessages() {
    return [new HumanMessage(this.value)];
  }
}
```

**作用**：包装一个纯文本字符串的提示值，由 `BaseStringPromptTemplate.formatPromptValue()` 创建。

**`toChatMessages()` 行为**：将文本包装为单条 `HumanMessage`，表示"当把文本提示作为聊天输入时，视为用户发送的消息"。

**使用场景**：`PromptTemplate`、`FewShotPromptTemplate` 等字符串提示模板的输出类型。

---

### `ChatPromptValue`

```typescript
export class ChatPromptValue
  extends BasePromptValue
  implements ChatPromptValueInterface
{
  lc_namespace = ["langchain_core", "prompt_values"];
  lc_serializable = true;
  static lc_name() { return "ChatPromptValue"; }
  
  messages: BaseMessage[];
  
  constructor(messages: BaseMessage[]);
  constructor(fields: ChatPromptValueFields);
  constructor(fields: BaseMessage[] | ChatPromptValueFields) {
    if (Array.isArray(fields)) {
      fields = { messages: fields };
    }
    super(fields);
    this.messages = fields.messages;
  }
  
  toString() { return getBufferString(this.messages); }
  
  toChatMessages() { return this.messages; }
}
```

**作用**：包装一个 `BaseMessage[]` 数组的提示值，由 `BaseChatPromptTemplate.formatPromptValue()` 创建。

**构造函数**：支持两种形式——直接传入消息数组，或传入 `{ messages: [...] }` 字段对象。

**`toString()` 行为**：调用 `getBufferString(messages)` 将消息列表序列化为可读字符串（通常格式如 `"Human: ...\nAI: ..."`）。

**`toChatMessages()` 行为**：直接返回 `this.messages`。

**使用场景**：`ChatPromptTemplate`、`FewShotChatMessagePromptTemplate`、`StructuredPrompt` 等聊天提示模板的输出类型。

---

### `ImagePromptValue`

```typescript
export class ImagePromptValue extends BasePromptValue {
  lc_namespace = ["langchain_core", "prompt_values"];
  lc_serializable = true;
  static lc_name() { return "ImagePromptValue"; }
  
  imageUrl: ImageContent;
  value: string;  // 忽略（@ignore）
  
  constructor(fields: ImagePromptValueFields);
  constructor(fields: ImageContent);
  constructor(fields: ImageContent | ImagePromptValueFields) {
    if (!("imageUrl" in fields)) {
      fields = { imageUrl: fields };
    }
    super(fields);
    this.imageUrl = fields.imageUrl;
  }
  
  toString() { return this.imageUrl.url; }
  
  toChatMessages() {
    return [
      new HumanMessage({
        content: [{
          type: "image_url",
          image_url: {
            detail: this.imageUrl.detail,
            url: this.imageUrl.url,
          },
        }],
      }),
    ];
  }
}
```

**作用**：包装图片 URL 的提示值，由 `ImagePromptTemplate.formatPromptValue()` 创建。

**构造函数**：支持两种形式——直接传入 `ImageContent`（`{ url, detail? }`），或传入 `{ imageUrl: ImageContent }`。

**`toString()` 行为**：返回图片 URL 字符串。

**`toChatMessages()` 行为**：生成一条包含图片内容块的 `HumanMessage`，使图片提示可以被聊天模型使用。

**使用场景**：`ImagePromptTemplate` 的输出类型。

---

## `ImageContent` 类型

```typescript
export type ImageContent = {
  detail?: "auto" | "low" | "high";  // 图片细节级别（影响 token 消耗和处理精度）
  url: string;                        // 图片 URL 或 base64 编码数据
};
```

**`detail` 参数**（来自 OpenAI Vision API）：
- `"low"`：低细节，固定 token 消耗
- `"high"`：高细节，更多细节但消耗更多 token
- `"auto"`：自动选择（默认）

---

## 类型关系图

```
BasePromptValueInterface (interface)
  ├── StringPromptValueInterface (interface)
  └── ChatPromptValueInterface (interface)

Serializable
  └── BasePromptValue (abstract class)
        ├── StringPromptValue  → 由 PromptTemplate、FewShotPromptTemplate 产出
        ├── ChatPromptValue    → 由 ChatPromptTemplate、StructuredPrompt 等产出
        └── ImagePromptValue   → 由 ImagePromptTemplate 产出
```

---

## 设计思路

1. **统一输出契约**：不同类型的提示（文本、聊天、图片）通过统一的 `BasePromptValueInterface` 暴露 `toString()` 和 `toChatMessages()` 方法，使 LLM 无需关心提示的具体类型。

2. **双向适配**：
   - `StringPromptValue.toChatMessages()` 允许文本提示被聊天模型使用（包装为 `HumanMessage`）
   - `ChatPromptValue.toString()` 允许聊天提示被文本模型使用（序列化为字符串）
   - 这种双向转换使得提示模板可以跨模型类型复用

3. **序列化支持**：所有具体类都设置 `lc_serializable = true` 和具体的 `lc_namespace`，支持 LangChain 的通用序列化机制。

4. **`value` 字段的 `@ignore`**：`ImagePromptValue` 的 `value` 属性标记为 `@ignore`，这是为了保持接口兼容性（父类可能要求该字段），但实际不参与主要功能。

---

## 与其他文件的关系

| 关联文件 | 关系说明 |
|----------|----------|
| `prompts/base.ts` | `BasePromptTemplate.RunOutput` 约束为 `BasePromptValueInterface` |
| `prompts/string.ts` | `BaseStringPromptTemplate.formatPromptValue()` 创建并返回 `StringPromptValue` |
| `prompts/chat.ts` | `BaseChatPromptTemplate.formatPromptValue()` 创建并返回 `ChatPromptValue`；使用 `ChatPromptValueInterface` |
| `prompts/image.ts` | `ImagePromptTemplate.formatPromptValue()` 创建并返回 `ImagePromptValue` |
| `prompts/structured.ts` | `StructuredPrompt.pipe()` 接收 `ChatPromptValueInterface` 作为输入类型约束 |
| `messages/base.ts` | 使用 `BaseMessage` 类型 |
| `messages/human.ts` | `StringPromptValue.toChatMessages()` 和 `ImagePromptValue.toChatMessages()` 创建 `HumanMessage` |
| `messages/utils.ts` | `ChatPromptValue.toString()` 调用 `getBufferString()` |
| `load/serializable.ts` | 继承 `Serializable` 基类 |
