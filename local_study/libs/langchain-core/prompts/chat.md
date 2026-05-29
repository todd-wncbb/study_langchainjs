# chat.ts — 聊天提示模板体系

## 文件概述

**文件路径**：`libs/langchain-core/src/prompts/chat.ts`

该文件是 LangChain 提示模板中最复杂的模块，定义了聊天模型（Chat Model）专用的提示模板体系。它构建了一套完整的类层次结构，支持多种角色消息（Human、AI、System、Chat）、消息占位符、多模态内容（文本+图片），以及从各种便捷格式自动转换为规范的消息模板。

---

## 类层次结构

```
Runnable
├── BaseMessagePromptTemplate          (消息提示模板抽象基类)
│   ├── MessagesPlaceholder            (消息占位符)
│   ├── BaseMessageStringPromptTemplate (字符串消息模板抽象基类)
│   │   └── ChatMessagePromptTemplate  (自定义角色消息模板)
│   └── _StringImageMessagePromptTemplate (文本+图片消息模板，内部类)
│       ├── HumanMessagePromptTemplate
│       ├── AIMessagePromptTemplate
│       └── SystemMessagePromptTemplate
└── BasePromptTemplate
    └── BaseChatPromptTemplate         (聊天提示模板抽象基类)
        ├── ChatPromptTemplate         (完整的聊天提示模板)
        └── FewShotChatMessagePromptTemplate (见 few_shot.ts)
```

---

## 核心类详解

### `BaseMessagePromptTemplate<RunInput, RunOutput>`

```typescript
export abstract class BaseMessagePromptTemplate<
  RunInput extends InputValues = any,
  RunOutput extends BaseMessage[] = BaseMessage[],
> extends Runnable<RunInput, RunOutput>
```

**作用**：单个消息模板的抽象基类。每个实例代表对话中的一条消息（或多条消息）的模板。

**抽象成员**：
- `inputVariables`：该消息模板所需的输入变量名
- `formatMessages(values)`：核心方法，将值格式化为 `BaseMessage[]`

**实现方法**：
- `invoke(input, options?)`：LCEL 调用入口，调用 `formatMessages`

---

### `MessagesPlaceholder<RunInput>`

```typescript
export class MessagesPlaceholder<RunInput extends InputValues = any>
  extends BaseMessagePromptTemplate<RunInput>
```

**作用**：消息占位符，允许在聊天模板中插入一个变量，该变量在格式化时会被替换为一组 `BaseMessage` 实例（例如聊天历史）。

**字段**：
- `variableName`：占位符对应的变量名
- `optional`：若为 `true`，当变量缺失时返回空数组而非抛出错误

**构造函数（支持两种形式）**：
```typescript
// 简写形式
new MessagesPlaceholder("chatHistory")

// 完整形式
new MessagesPlaceholder({ variableName: "chatHistory", optional: true })
```

**`formatMessages(values)` 逻辑**：
1. 从 `values` 取出对应变量值
2. 若 `optional` 且值为空，返回 `[]`
3. 值可为单个或数组，每项通过 `coerceMessageLikeToMessage` 转换为 `BaseMessage`
4. 转换失败时抛出带 `"InputFormatError"` 名称的错误，并附带可读的错误信息

---

### `BaseMessageStringPromptTemplate<RunInput>`

```typescript
export abstract class BaseMessageStringPromptTemplate<RunInput extends InputValues = any>
  extends BaseMessagePromptTemplate<RunInput>
```

**作用**：基于字符串模板的消息模板抽象基类，内部持有一个 `BaseStringPromptTemplate` 实例来处理字符串格式化。

**属性**：
- `prompt: BaseStringPromptTemplate`：内部的字符串模板

**构造函数（支持两种形式）**：
```typescript
// 直接传入字符串模板
new SomeMessageTemplate(promptTemplate)

// 字段对象形式
new SomeMessageTemplate({ prompt: promptTemplate })
```

**`inputVariables` getter**：直接代理到 `this.prompt.inputVariables`。

**`formatMessages(values)`**：调用抽象方法 `format(values)` 获得单条消息，包装为数组。

---

### `ChatMessagePromptTemplate<RunInput>`

**作用**：支持任意自定义角色的消息模板（`ChatMessage`），适用于非标准角色。

**额外字段**：`role: string`（自定义角色名）

**静态工厂**：
```typescript
ChatMessagePromptTemplate.fromTemplate("Hello {name}", "custom-role")
```

**`format(values)`**：调用内部 `prompt.format(values)` 得到文本，包装为 `new ChatMessage(text, role)`。

---

### `_StringImageMessagePromptTemplate<RunInput, RunOutput>`（内部类）

**作用**：支持多模态内容的消息模板基类（文本 + 图片）。这是一个包私有类（不导出），是 `HumanMessagePromptTemplate`、`AIMessagePromptTemplate`、`SystemMessagePromptTemplate` 的共同父类。

**`prompt` 属性**：可以是单个字符串模板，也可以是数组（混合文本、图片、字典模板）：
```typescript
prompt:
  | BaseStringPromptTemplate
  | Array<
      | BaseStringPromptTemplate
      | ImagePromptTemplate
      | DictPromptTemplate
      | MessageStringPromptTemplateFields
    >
```

**`fromTemplate(template, additionalOptions?)` 静态方法**的解析逻辑：
1. 字符串 → 创建 `PromptTemplate`
2. 文本对象 `{ text: "..." }` → 创建带附加字段的 `PromptTemplate`
3. 图片对象 `{ image_url: "..." }` → 解析图片 URL 中的变量，创建 `ImagePromptTemplate`
4. 一般对象 → 创建 `DictPromptTemplate`

**`format(input)` 方法**：
- 单个字符串模板：直接格式化，调用 `createMessage(text)` 创建消息
- 数组模板：迭代每个子模板，分别格式化，将结果合并为 `MessageContent`（内容块数组），最后创建多模态消息

---

### `HumanMessagePromptTemplate`、`AIMessagePromptTemplate`、`SystemMessagePromptTemplate`

这三个类继承自 `_StringImageMessagePromptTemplate`，各自实现 `static _messageClass()` 返回对应的消息类型。

```typescript
export class HumanMessagePromptTemplate extends _StringImageMessagePromptTemplate {
  static _messageClass(): typeof HumanMessage { return HumanMessage; }
  static lc_name() { return "HumanMessagePromptTemplate"; }
}
```

**使用示例**：
```typescript
// 字符串消息
const humanMsg = HumanMessagePromptTemplate.fromTemplate("Hello {name}!");

// 多模态消息
const multiModalMsg = HumanMessagePromptTemplate.fromTemplate([
  { text: "Describe this image: " },
  { image_url: "{imageUrl}" },
]);
```

---

### `BaseChatPromptTemplate<RunInput, PartialVariableName>`

```typescript
export abstract class BaseChatPromptTemplate<...>
  extends BasePromptTemplate<RunInput, ChatPromptValueInterface, PartialVariableName>
```

**作用**：聊天提示模板的中间抽象层，固化 `RunOutput` 为 `ChatPromptValueInterface`。

**关键实现**：
- `format(values)`：调用 `formatPromptValue(values).toString()`
- `formatPromptValue(values)`：调用 `formatMessages(values)` 得到消息数组，包装为 `ChatPromptValue`

---

### `ChatPromptTemplate<RunInput, PartialVariableName>`

```typescript
export class ChatPromptTemplate<RunInput, PartialVariableName>
  extends BaseChatPromptTemplate<RunInput, PartialVariableName>
  implements ChatPromptTemplateInput<RunInput, PartialVariableName>
```

这是整个模块的核心类，代表一个完整的聊天提示模板。

#### 核心字段

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `promptMessages` | `Array<BaseMessagePromptTemplate \| BaseMessage>` | — | 消息模板列表 |
| `validateTemplate` | `boolean` | `true` | 是否验证模板 |
| `templateFormat` | `TemplateFormat` | `"f-string"` | 模板格式 |

**序列化别名**：`promptMessages` → `messages`（通过 `lc_aliases`）

#### 构造函数验证逻辑

若 `validateTemplate` 为 `true`：
1. 收集所有 `promptMessages` 中的 `inputVariables`
2. 与 `this.inputVariables + partialVariables 的键` 做双向差集比较
3. 若有变量在 `inputVariables` 中声明但未在消息中使用 → 报错
4. 若有变量在消息中使用但未在 `inputVariables` 中声明 → 报错

#### `formatMessages(values)` 方法

```typescript
async formatMessages(values: TypedPromptInputValues<RunInput>): Promise<BaseMessage[]>
```

**执行流程**：
1. `mergePartialAndUserVariables(values)` 合并所有变量
2. 遍历 `promptMessages`：
   - 若为 `BaseMessage` 实例：直接使用（调用 `_parseImagePrompts` 处理图片 URL）
   - 若为 `BaseMessagePromptTemplate`：提取所需变量，调用 `formatMessages`
3. Mustache 格式时传递全部变量；f-string 格式时只传递各消息所需的变量

#### `partial(values)` 方法

**作用**：预填充部分变量，返回新的 `ChatPromptTemplate`。

#### 静态工厂方法

##### `fromMessages(promptMessages, extra?): ChatPromptTemplate`

这是最主要的创建方式，支持多种输入形式：

```typescript
ChatPromptTemplate.fromMessages([
  // 1. 已有的消息模板实例
  SystemMessagePromptTemplate.fromTemplate("You are {role}."),
  
  // 2. 元组形式（自动转换）
  ["human", "Hello {name}!"],
  ["ai", "Hi there!"],
  
  // 3. BaseMessage 实例
  new SystemMessage("Fixed system message"),
  
  // 4. 占位符元组
  ["placeholder", "{chatHistory}"],
  
  // 5. 嵌套的 ChatPromptTemplate（自动展开）
  anotherChatPromptTemplate,
])
```

**内部转换**（`_coerceMessagePromptTemplateLike`）：
- 元组 `["role", "template"]` → 对应的消息模板类
- `["placeholder", "{varName}"]` → `MessagesPlaceholder`
- 普通消息 `BaseMessage` → 对应的消息模板类（通过 `fromTemplate` 方法）
- 已有模板 → 直接使用

##### `fromTemplate(template, options?): ChatPromptTemplate`

将单个字符串转换为包含一条 `HumanMessage` 的聊天模板，便于快速创建：
```typescript
const prompt = ChatPromptTemplate.fromTemplate("Tell me about {topic}");
// 等价于包含一条 HumanMessagePromptTemplate 的 ChatPromptTemplate
```

---

## 设计思路

1. **统一的消息抽象**：不同来源的消息（原始消息、字符串元组、消息模板）都通过 `_coerceMessagePromptTemplateLike` 统一转换，提供极大的使用灵活性。

2. **多模态扩展**：`_StringImageMessagePromptTemplate` 将文本和图片模板统一处理，支持混合内容的聊天消息，适应现代多模态 LLM 的需求。

3. **模板验证双向检查**：构造时验证 `inputVariables` 与消息中变量的一致性，防止"声明了但没用"或"用了但没声明"两类常见错误。

4. **Mustache 格式的特殊处理**：Mustache 格式默认关闭验证（因为动态特性），且在 `formatMessages` 时传递全部变量（因为 mustache sections 可能动态使用变量）。

---

## 与其他文件的关系

| 关联文件 | 关系说明 |
|----------|----------|
| `prompts/base.ts` | `BaseChatPromptTemplate` 继承 `BasePromptTemplate` |
| `prompts/string.ts` | `BaseMessageStringPromptTemplate` 持有 `BaseStringPromptTemplate` |
| `prompts/prompt.ts` | 内部使用 `PromptTemplate.fromTemplate` 创建消息模板 |
| `prompts/image.ts` | 多模态消息使用 `ImagePromptTemplate` |
| `prompts/dict.ts` | 多模态消息使用 `DictPromptTemplate` |
| `prompts/template.ts` | 使用 `parseFString`、`parseMustache`、`TemplateFormat` |
| `prompts/few_shot.ts` | `FewShotChatMessagePromptTemplate` 继承 `BaseChatPromptTemplate` |
| `prompts/structured.ts` | `StructuredPrompt` 继承 `ChatPromptTemplate` |
| `prompt_values.ts` | 使用 `ChatPromptValue`、`ChatPromptValueInterface` |
| `messages/index.ts` | 使用各种消息类型和 `coerceMessageLikeToMessage` |
