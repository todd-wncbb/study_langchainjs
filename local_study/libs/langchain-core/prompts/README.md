# langchain-core/prompts 模块总览

## 模块简介

`prompts` 模块是 LangChain.js 核心库中负责**提示词工程（Prompt Engineering）**的基础设施。它提供了一套完整的提示模板体系，将原始字符串模板转换为类型安全、可组合、可序列化的提示对象，作为 LangChain Expression Language (LCEL) 链的第一个环节。

该模块涉及 12 个源文件，覆盖以下功能：
- 模板解析与渲染（f-string / mustache）
- 字符串提示、聊天消息提示、图片提示
- 少样本（few-shot）提示
- 流水线（pipeline）组合提示
- 结构化输出提示
- 提示值类型抽象
- 序列化支持

---

## 架构图

### 类继承关系

```mermaid
classDiagram
    direction TB

    class Runnable {
        +invoke()
        +pipe()
    }

    class BasePromptTemplate {
        +inputVariables: string[]
        +partialVariables
        +outputParser?
        +format()* abstract
        +formatPromptValue()* abstract
        +partial()* abstract
        +_getPromptType()* abstract
        +mergePartialAndUserVariables()
        +invoke()
    }

    class BaseStringPromptTemplate {
        +formatPromptValue() → StringPromptValue
    }

    class BaseChatPromptTemplate {
        +format()
        +formatPromptValue() → ChatPromptValue
        +formatMessages()* abstract
    }

    class PromptTemplate {
        +template: string
        +templateFormat
        +format()
        +fromTemplate()$
        +partial()
        +serialize()
    }

    class FewShotPromptTemplate {
        +examples? or exampleSelector
        +examplePrompt: PromptTemplate
        +prefix, suffix, separator
        +format()
    }

    class ChatPromptTemplate {
        +promptMessages[]
        +formatMessages()
        +partial()
        +fromMessages()$
        +fromTemplate()$
    }

    class FewShotChatMessagePromptTemplate {
        +examples? or exampleSelector
        +examplePrompt
        +formatMessages()
    }

    class StructuredPrompt {
        +schema
        +method?
        +pipe() ← 自动调用 withStructuredOutput
        +fromMessagesAndSchema()$
    }

    class ImagePromptTemplate {
        +template: Record
        +format() → ImageContent
        +formatPromptValue() → ImagePromptValue
    }

    class PipelinePromptTemplate {
        +pipelinePrompts[]
        +finalPrompt
        +computeInputValues()
        +formatPipelinePrompts()
    }

    class BaseMessagePromptTemplate {
        +inputVariables
        +formatMessages()* abstract
        +invoke()
    }

    class MessagesPlaceholder {
        +variableName
        +optional
        +formatMessages()
    }

    class BaseMessageStringPromptTemplate {
        +prompt: BaseStringPromptTemplate
        +format()* abstract
        +formatMessages()
    }

    class ChatMessagePromptTemplate {
        +role: string
        +format()
        +fromTemplate()$
    }

    class HumanMessagePromptTemplate
    class AIMessagePromptTemplate
    class SystemMessagePromptTemplate

    Runnable <|-- BasePromptTemplate
    Runnable <|-- BaseMessagePromptTemplate
    BasePromptTemplate <|-- BaseStringPromptTemplate
    BasePromptTemplate <|-- BaseChatPromptTemplate
    BasePromptTemplate <|-- ImagePromptTemplate
    BasePromptTemplate <|-- PipelinePromptTemplate
    BaseStringPromptTemplate <|-- PromptTemplate
    BaseStringPromptTemplate <|-- FewShotPromptTemplate
    BaseChatPromptTemplate <|-- ChatPromptTemplate
    BaseChatPromptTemplate <|-- FewShotChatMessagePromptTemplate
    ChatPromptTemplate <|-- StructuredPrompt
    BaseMessagePromptTemplate <|-- MessagesPlaceholder
    BaseMessagePromptTemplate <|-- BaseMessageStringPromptTemplate
    BaseMessageStringPromptTemplate <|-- ChatMessagePromptTemplate
    BaseMessagePromptTemplate <|-- HumanMessagePromptTemplate
    BaseMessagePromptTemplate <|-- AIMessagePromptTemplate
    BaseMessagePromptTemplate <|-- SystemMessagePromptTemplate
```

### 提示值（PromptValue）类型体系

```mermaid
classDiagram
    direction LR

    class BasePromptValueInterface {
        <<interface>>
        +toString() string
        +toChatMessages() BaseMessage[]
    }

    class StringPromptValue {
        +value: string
        +toString() → value
        +toChatMessages() → [HumanMessage(value)]
    }

    class ChatPromptValue {
        +messages: BaseMessage[]
        +toString() → getBufferString(messages)
        +toChatMessages() → messages
    }

    class ImagePromptValue {
        +imageUrl: ImageContent
        +toString() → imageUrl.url
        +toChatMessages() → [HumanMessage(image_url)]
    }

    BasePromptValueInterface <|.. StringPromptValue
    BasePromptValueInterface <|.. ChatPromptValue
    BasePromptValueInterface <|.. ImagePromptValue
```

### 数据流向图（ASCII）

```
用户输入值 (InputValues)
        │
        ▼
┌─────────────────────────────────────────────────────────────────┐
│                    提示模板 (PromptTemplate)                      │
│                                                                  │
│  partialVariables  ──┐                                           │
│  userVariables    ──┤──►  mergePartialAndUserVariables()         │
│                      └──►  → allValues                           │
│                                    │                             │
│                                    ▼                             │
│                   template.ts 渲染引擎                            │
│                   ├── parseFString / parseMustache               │
│                   └── interpolateFString / interpolateMustache   │
│                                    │                             │
│                                    ▼                             │
│                         格式化后的内容                            │
└──────────────────────────────┬──────────────────────────────────┘
                               │ formatPromptValue()
                               ▼
               ┌───────────────────────────────┐
               │         PromptValue           │
               │  ┌─────────────────────────┐  │
               │  │ StringPromptValue       │  │
               │  │ ChatPromptValue         │  │
               │  │ ImagePromptValue        │  │
               │  └─────────────────────────┘  │
               │  .toString()  .toChatMessages()│
               └───────────────────────────────┘
                               │
                               ▼ (通过 LCEL pipe)
                          LLM / ChatModel
```

---

## 文件索引

| 文件 | 文档 | 核心导出 | 简要说明 |
|------|------|----------|----------|
| `prompt_values.ts` | [prompt_values.md](./prompt_values.md) | `StringPromptValue`, `ChatPromptValue`, `ImagePromptValue` | 提示值类型（模板输出的包装对象） |
| `prompts/base.ts` | [base.md](./base.md) | `BasePromptTemplate`, `BasePromptTemplateInput` | 所有提示模板的抽象基类 |
| `prompts/template.ts` | [template.md](./template.md) | `parseFString`, `parseMustache`, `renderTemplate`, `checkValidTemplate` | 模板解析与渲染引擎 |
| `prompts/string.ts` | [string.md](./string.md) | `BaseStringPromptTemplate` | 字符串输出提示模板的中间抽象层 |
| `prompts/prompt.ts` | [prompt.md](./prompt.md) | `PromptTemplate`, `ParamsFromFString` | 基础文本提示模板（最常用） |
| `prompts/chat.ts` | [chat.md](./chat.md) | `ChatPromptTemplate`, `HumanMessagePromptTemplate`, `AIMessagePromptTemplate`, `SystemMessagePromptTemplate`, `MessagesPlaceholder` | 聊天模型提示模板体系 |
| `prompts/few_shot.ts` | [few_shot.md](./few_shot.md) | `FewShotPromptTemplate`, `FewShotChatMessagePromptTemplate` | 少样本学习提示模板 |
| `prompts/image.ts` | [image.md](./image.md) | `ImagePromptTemplate` | 多模态图片提示模板 |
| `prompts/dict.ts` | [dict.md](./dict.md) | `DictPromptTemplate` | 字典结构内容块提示模板 |
| `prompts/structured.ts` | [structured.md](./structured.md) | `StructuredPrompt` | 结构化输出提示模板 |
| `prompts/pipeline.ts` | [pipeline.md](./pipeline.md) | `PipelinePromptTemplate` | 流水线组合提示模板 |
| `prompts/serde.ts` | [serde.md](./serde.md) | `SerializedPromptTemplate`, `SerializedFewShotTemplate` | 序列化/反序列化类型定义 |

---

## 模块分层说明

### 第 0 层：模板引擎（无依赖）

```
template.ts
```

纯函数库，提供 f-string 和 mustache 两种模板的解析、插值和验证功能，不依赖其他提示模块。

### 第 1 层：提示值（无依赖）

```
prompt_values.ts
```

定义提示模板输出的包装类型（`StringPromptValue`、`ChatPromptValue`、`ImagePromptValue`），依赖消息类型但不依赖提示模板。

### 第 2 层：抽象基类

```
base.ts → (依赖) prompt_values.ts
string.ts → (依赖) base.ts, prompt_values.ts
```

`BasePromptTemplate` 定义所有模板的通用接口。`BaseStringPromptTemplate` 进一步缩小为字符串输出的专属父类。

### 第 3 层：核心实现类

```
prompt.ts → (依赖) string.ts, template.ts
image.ts  → (依赖) base.ts, template.ts, prompt_values.ts
dict.ts   → (依赖) runnables/base.ts, template.ts
```

最基础的具体提示模板实现。

### 第 4 层：聊天提示体系

```
chat.ts → (依赖) base.ts, string.ts, prompt.ts, image.ts, dict.ts, template.ts
```

基于第 3 层构建的聊天模型专用模板，最为复杂。

### 第 5 层：高级功能

```
few_shot.ts   → (依赖) string.ts, chat.ts, prompt.ts, template.ts
structured.ts → (依赖) chat.ts, runnables/base.ts
pipeline.ts   → (依赖) base.ts, chat.ts
```

在核心实现基础上提供少样本、结构化输出、流水线组合等高级功能。

### 工具层

```
serde.ts → (依赖) template.ts（TemplateFormat 类型）
```

纯类型定义文件，为序列化提供数据格式规范。

---

## 快速入门

### 最简单：PromptTemplate

```typescript
import { PromptTemplate } from "@langchain/core/prompts";

// 自动推断类型：inputVariables 自动设为 ["name"]
const prompt = PromptTemplate.fromTemplate("Hello, {name}! How are you?");
const result = await prompt.format({ name: "Alice" });
// → "Hello, Alice! How are you?"
```

### 聊天提示：ChatPromptTemplate

```typescript
import { ChatPromptTemplate } from "@langchain/core/prompts";

const prompt = ChatPromptTemplate.fromMessages([
  ["system", "You are a helpful assistant named {assistantName}."],
  ["human", "{userInput}"],
]);

const messages = await prompt.formatMessages({
  assistantName: "Luna",
  userInput: "What is LangChain?",
});
// → [SystemMessage("You are a helpful assistant named Luna."), HumanMessage("What is LangChain?")]
```

### 少样本学习：FewShotPromptTemplate

```typescript
import { FewShotPromptTemplate, PromptTemplate } from "@langchain/core/prompts";

const examplePrompt = PromptTemplate.fromTemplate("Q: {question}\nA: {answer}");

const prompt = new FewShotPromptTemplate({
  examples: [
    { question: "What is 2+2?", answer: "4" },
    { question: "What is the capital of France?", answer: "Paris" },
  ],
  examplePrompt,
  suffix: "Q: {question}\nA:",
  inputVariables: ["question"],
});

const result = await prompt.format({ question: "What is 3+3?" });
```

### 多模态：图片 + 文字

```typescript
import { HumanMessagePromptTemplate } from "@langchain/core/prompts";

const prompt = HumanMessagePromptTemplate.fromTemplate([
  { text: "Describe what you see in this image:" },
  { image_url: "{imageUrl}" },
]);

const message = await prompt.formatMessages({ imageUrl: "https://..." });
```

### 结构化输出：StructuredPrompt

```typescript
import { StructuredPrompt } from "@langchain/core/prompts";
import { ChatOpenAI } from "@langchain/openai";

const prompt = StructuredPrompt.fromMessagesAndSchema(
  [["human", "Extract key info from: {text}"]],
  { type: "object", properties: { name: { type: "string" } } }
);

// pipe() 自动调用 model.withStructuredOutput(schema)
const chain = prompt.pipe(new ChatOpenAI());
```

### 流水线组合：PipelinePromptTemplate

```typescript
import { PipelinePromptTemplate, PromptTemplate } from "@langchain/core/prompts";

const composedPrompt = new PipelinePromptTemplate({
  pipelinePrompts: [
    { name: "intro", prompt: PromptTemplate.fromTemplate("I am {role}.") },
    { name: "task", prompt: PromptTemplate.fromTemplate("Your task: {task}") },
  ],
  finalPrompt: PromptTemplate.fromTemplate("{intro}\n{task}"),
});
```

---

## 关键设计模式

### 1. Runnable 集成

所有提示模板都继承 `Runnable`，可以直接参与 LCEL 链：
```typescript
const chain = prompt.pipe(llm).pipe(outputParser);
const result = await chain.invoke({ name: "Alice" });
```

### 2. Partial 变量预填充

```typescript
// 预填充部分变量，减少运行时所需参数
const promptWithDate = await prompt.partial({ date: () => new Date().toISOString() });
const result = await promptWithDate.format({ name: "Alice" });
```

`partialVariables` 支持：
- 静态字符串值
- 同步/异步函数（每次调用时重新计算，如获取当前时间）

### 3. 模板格式切换

```typescript
// 默认 f-string 格式
const fstringPrompt = PromptTemplate.fromTemplate("Hello {name}");

// mustache 格式（支持循环、条件等高级逻辑）
const mustachePrompt = PromptTemplate.fromTemplate(
  "Hello {{name}}{{#items}}, {{.}}{{/items}}",
  { templateFormat: "mustache" }
);
```

### 4. 类型安全推断

f-string 格式支持从模板字符串静态推断变量类型：
```typescript
const prompt = PromptTemplate.fromTemplate("Hello {name}, you are {age}!");
// TypeScript 知道 format() 需要 { name: any; age: any; ... }
await prompt.format({ name: "Alice", age: 30 });
//                    ↑ 有 IDE 自动补全提示
```

---

## 注意事项

1. **`"stop"` 是保留变量名**：不能将 `"stop"` 作为输入变量名，它被 LangChain 内部用于生成停止控制。

2. **Mustache 模板不支持验证**：由于 mustache 的动态特性（sections、函数等），`validateTemplate` 对 mustache 格式无效，默认不验证。

3. **`FewShotPromptTemplate` 不可序列化（若使用 `exampleSelector`）**：使用动态示例选择器时，`lc_serializable = false`，无法通过 `serialize()` 保存。

4. **`PipelinePromptTemplate.serialize()` 未实现**：调用会抛出 `"Not implemented."` 错误。

5. **`StructuredPrompt` 必须连接支持 `withStructuredOutput` 的模型**：若 pipe 到不支持结构化输出的 Runnable，会立即抛出错误。
