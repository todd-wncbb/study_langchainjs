# few_shot.ts — 少样本提示模板

## 文件概述

**文件路径**：`libs/langchain-core/src/prompts/few_shot.ts`

该文件实现了**少样本学习（Few-Shot Learning）**提示模板，通过在提示中嵌入若干示例来引导 LLM 产生期望格式的输出。文件提供了两种变体：`FewShotPromptTemplate`（文本输出）和 `FewShotChatMessagePromptTemplate`（聊天消息输出），同时支持静态示例列表和动态示例选择器两种模式。

---

## 核心概念

少样本提示的典型结构：

```
[prefix]

[example 1]
[example 2]
...

[suffix + 用户输入占位符]
```

每个示例由 `examplePrompt` 模板格式化，多个示例之间用 `exampleSeparator` 分隔。

---

## `FewShotPromptTemplate`

### 接口：`FewShotPromptTemplateInput`

```typescript
export interface FewShotPromptTemplateInput extends BasePromptTemplateInput<InputValues> {
  examples?: Example[];                       // 静态示例列表（与 exampleSelector 二选一）
  exampleSelector?: BaseExampleSelector;      // 动态示例选择器（与 examples 二选一）
  examplePrompt: PromptTemplate;             // 单个示例的格式化模板
  exampleSeparator?: string;                 // 示例间分隔符，默认 "\n\n"
  prefix?: string;                           // 所有示例前的文本，默认 ""
  suffix?: string;                           // 所有示例后的文本（通常包含用户输入占位符）
  templateFormat?: TemplateFormat;           // 模板格式，默认 "f-string"
  validateTemplate?: boolean;               // 是否验证模板
}
```

### 类：`FewShotPromptTemplate`

```typescript
export class FewShotPromptTemplate
  extends BaseStringPromptTemplate
  implements FewShotPromptTemplateInput
```

**注意**：`lc_serializable = false`，因为 `exampleSelector`（动态选择器）无法序列化。

#### 属性

| 属性 | 默认值 | 说明 |
|------|--------|------|
| `examples` | `undefined` | 静态示例数组 |
| `exampleSelector` | `undefined` | 动态示例选择器 |
| `examplePrompt` | — | 单个示例的格式化模板（必填） |
| `suffix` | `""` | 示例后的模板文本 |
| `exampleSeparator` | `"\n\n"` | 示例间分隔符 |
| `prefix` | `""` | 示例前的模板文本 |
| `templateFormat` | `"f-string"` | 模板格式 |
| `validateTemplate` | `true` | 是否验证 |

#### 构造函数校验

```typescript
constructor(input: FewShotPromptTemplateInput) {
  // 不能同时提供 examples 和 exampleSelector
  if (this.examples !== undefined && this.exampleSelector !== undefined) {
    throw new Error("Only one of 'examples' and 'example_selector' should be provided");
  }
  // 必须提供其中一个
  if (this.examples === undefined && this.exampleSelector === undefined) {
    throw new Error("One of 'examples' and 'example_selector' should be provided");
  }
  // 验证 prefix + suffix 组成的模板格式
  if (this.validateTemplate) {
    checkValidTemplate(this.prefix + this.suffix, ...);
  }
}
```

#### 私有方法：`getExamples(inputVariables)`

```typescript
private async getExamples(inputVariables: InputValues): Promise<InputValues[]>
```

**作用**：获取要使用的示例列表：
- 若存在静态 `examples`，直接返回
- 若存在动态 `exampleSelector`，调用 `selectExamples(inputVariables)` 动态选取

动态选择器可以根据当前用户输入，选择语义最相关的示例（例如通过向量相似度搜索）。

#### 核心方法：`format(values): Promise<string>`

```typescript
async format(values: InputValues): Promise<string> {
  const allValues = await this.mergePartialAndUserVariables(values);
  const examples = await this.getExamples(allValues);
  
  // 用 examplePrompt 格式化每个示例
  const exampleStrings = await Promise.all(
    examples.map((example) => this.examplePrompt.format(example))
  );
  
  // 拼接：prefix + 各示例 + suffix
  const template = [this.prefix, ...exampleStrings, this.suffix].join(this.exampleSeparator);
  
  // 对最终模板进行变量替换（处理 suffix 中的用户输入占位符）
  return renderTemplate(template, this.templateFormat, allValues);
}
```

**执行流程可视化**：
```
输入: { adjective: "rainy" }
          ↓
getExamples({ adjective: "rainy" })
  → exampleSelector 选取相关示例
  → [{ input: "sunny", output: "gloomy" }]
          ↓
examplePrompt.format(example) 为每个示例
  → "Input: sunny\nOutput: gloomy"
          ↓
拼接: prefix + "\n\n" + exampleString + "\n\n" + suffix
          ↓
renderTemplate(合并模板, "f-string", { adjective: "rainy" })
          ↓
最终字符串: "Give the antonym...\n\nInput: sunny\n..."
```

#### 序列化方法

- `serialize(): SerializedFewShotTemplate`：若使用 `exampleSelector` 则不支持序列化（抛错）
- `static async deserialize(data): Promise<FewShotPromptTemplate>`：支持反序列化（仅限静态示例）

---

## `FewShotChatMessagePromptTemplate`

### 接口：`FewShotChatMessagePromptTemplateInput`

与 `FewShotPromptTemplateInput` 类似，但 `examplePrompt` 类型为 `BaseMessagePromptTemplate | BaseChatPromptTemplate`，用于聊天消息格式的示例。

### 类：`FewShotChatMessagePromptTemplate<RunInput, PartialVariableName>`

```typescript
export class FewShotChatMessagePromptTemplate<RunInput, PartialVariableName>
  extends BaseChatPromptTemplate
  implements FewShotChatMessagePromptTemplateInput
```

**特点**：
- `lc_serializable = true`（可序列化）
- `_getPromptType()` 返回 `"few_shot_chat"`

#### `formatMessages(values): Promise<BaseMessage[]>`

```typescript
async formatMessages(values: TypedPromptInputValues<RunInput>): Promise<BaseMessage[]> {
  const allValues = await this.mergePartialAndUserVariables(values);
  let examples = await this.getExamples(allValues);

  // 筛选出每个示例中 examplePrompt 需要的变量
  examples = examples.map((example) => {
    const result: Record<string, any> = {};
    this.examplePrompt.inputVariables.forEach((inputVariable) => {
      result[inputVariable] = example[inputVariable];
    });
    return result;
  });

  const messages: BaseMessage[] = [];
  for (const example of examples) {
    const exampleMessages = await this.examplePrompt.formatMessages(example);
    messages.push(...exampleMessages);
  }
  return messages;
}
```

**关键区别**：与 `FewShotPromptTemplate.format()` 不同，这里每个示例会生成一组 `BaseMessage`，而不是拼接字符串。每个示例可能包含多条消息（如 Human/AI 对话对）。

#### `format(values): Promise<string>`

```typescript
async format(values: TypedPromptInputValues<RunInput>): Promise<string> {
  // ...
  const exampleMessages = await Promise.all(
    examples.map((example) => this.examplePrompt.formatMessages(example))
  );
  const exampleStrings = exampleMessages.flat().map((message) => message.content);
  const template = [this.prefix, ...exampleStrings, this.suffix].join(this.exampleSeparator);
  return renderTemplate(template, this.templateFormat, allValues);
}
```

---

## 使用示例

### 静态示例

```typescript
const examplePrompt = PromptTemplate.fromTemplate("Input: {input}\nOutput: {output}");

const fewShotPrompt = new FewShotPromptTemplate({
  examples: [
    { input: "happy", output: "sad" },
    { input: "tall", output: "short" },
  ],
  examplePrompt,
  prefix: "Give the antonym of every input",
  suffix: "Input: {adjective}\nOutput:",
  inputVariables: ["adjective"],
});

const result = await fewShotPrompt.format({ adjective: "rainy" });
// 输出:
// "Give the antonym of every input
//
// Input: happy
// Output: sad
//
// Input: tall
// Output: short
//
// Input: rainy
// Output:"
```

### 动态示例选择器

```typescript
const exampleSelector = await SemanticSimilarityExampleSelector.fromExamples(
  [...examples],
  new OpenAIEmbeddings(),
  HNSWLib,
  { k: 2 }
);

const dynamicPrompt = new FewShotPromptTemplate({
  exampleSelector,  // 使用动态选择器替代静态列表
  examplePrompt,
  prefix: "...",
  suffix: "Input: {adjective}\nOutput:",
  inputVariables: ["adjective"],
});
```

### 聊天格式少样本

```typescript
const examplePrompt = ChatPromptTemplate.fromMessages([
  ["human", "{question}"],
  ["ai", "{answer}"],
]);

const fewShotChat = new FewShotChatMessagePromptTemplate({
  examples: [
    { question: "2+2?", answer: "4" },
    { question: "3+3?", answer: "6" },
  ],
  examplePrompt,
  inputVariables: [],
});

const fullPrompt = ChatPromptTemplate.fromMessages([
  ["system", "You are a math tutor."],
  fewShotChat,
  ["human", "{question}"],
]);
```

---

## 设计思路

1. **两种示例来源分离关注点**：静态 `examples` 适合固定示例集，动态 `exampleSelector` 允许根据当前输入智能选择最相关示例，两者通过统一的 `getExamples()` 方法抽象，调用方无需感知差异。

2. **两种输出格式的平行设计**：`FewShotPromptTemplate`（字符串输出）和 `FewShotChatMessagePromptTemplate`（消息数组输出）几乎镜像对称，满足不同模型的输入格式需求。

3. **模板嵌套**：`examplePrompt` 本身也是一个 `PromptTemplate`（或 `ChatPromptTemplate`），每个示例通过它格式化，体现了模板的组合性设计。

---

## 与其他文件的关系

| 关联文件 | 关系说明 |
|----------|----------|
| `prompts/string.ts` | `FewShotPromptTemplate` 继承 `BaseStringPromptTemplate` |
| `prompts/chat.ts` | `FewShotChatMessagePromptTemplate` 继承 `BaseChatPromptTemplate` |
| `prompts/prompt.ts` | `examplePrompt` 使用 `PromptTemplate`；反序列化时调用 `PromptTemplate.deserialize` |
| `prompts/template.ts` | 使用 `checkValidTemplate`、`renderTemplate` |
| `prompts/serde.ts` | 序列化/反序列化使用 `SerializedFewShotTemplate` |
| `example_selectors/base.ts` | 动态选择器使用 `BaseExampleSelector` 接口 |
