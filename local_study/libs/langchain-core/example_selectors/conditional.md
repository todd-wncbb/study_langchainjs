# example_selectors/conditional.ts 详解

## 概述

`example_selectors/conditional.ts` 实现了**条件提示选择器（Conditional Prompt Selector）**。注意：这个文件与其他 example_selectors 文件有所不同——它不是选择"示例（Examples）"，而是选择"提示模板（Prompt Templates）"，根据当前使用的语言模型类型来决定使用哪个提示模板。

这解决了一个实际问题：不同类型的 LLM（基础 LLM vs Chat Model）需要不同格式的提示词，但业务逻辑代码希望以统一的方式调用，由框架自动选择合适的提示格式。

---

## 核心类与函数分析

### 1. `BasePromptSelector` 抽象类

```typescript
export abstract class BasePromptSelector {
  abstract getPrompt(llm: BaseLanguageModelInterface): BasePromptTemplate;

  async getPromptAsync(
    llm: BaseLanguageModelInterface,
    options?: BaseGetPromptAsyncOptions
  ): Promise<BasePromptTemplate> {
    const prompt = this.getPrompt(llm);
    return prompt.partial(options?.partialVariables ?? {});
  }
}
```

定义了根据语言模型选择提示模板的抽象接口：

- **`getPrompt(llm)`**：同步版本，子类必须实现，根据 llm 类型返回对应的提示模板。
- **`getPromptAsync(llm, options)`**：异步版本，基类已实现——调用 `getPrompt` 后再通过 `prompt.partial()` 预填充部分变量，生成一个新的提示模板。

---

### 2. `ConditionalPromptSelector` 类

```typescript
export class ConditionalPromptSelector extends BasePromptSelector {
  defaultPrompt: BasePromptTemplate;
  conditionals: Array<[
    condition: (llm: BaseLanguageModelInterface) => boolean,
    prompt: BasePromptTemplate,
  ]>;

  getPrompt(llm: BaseLanguageModelInterface): BasePromptTemplate {
    for (const [condition, prompt] of this.conditionals) {
      if (condition(llm)) {
        return prompt;
      }
    }
    return this.defaultPrompt;
  }
}
```

`BasePromptSelector` 的具体实现：

- **`defaultPrompt`**：默认提示模板（当所有条件都不满足时使用）
- **`conditionals`**：条件-提示对数组，按顺序检查，返回第一个满足条件的提示
- **条件的顺序性**：越具体的条件应排在前面，默认提示作为兜底

---

### 3. 类型守卫函数

```typescript
export function isLLM(llm: BaseLanguageModelInterface): llm is BaseLLM {
  return llm._modelType() === "base_llm";
}

export function isChatModel(llm: BaseLanguageModelInterface): llm is BaseChatModel {
  return llm._modelType() === "base_chat_model";
}
```

两个 TypeScript 类型守卫函数，通过调用模型的 `_modelType()` 方法判断类型，常用作 `conditionals` 中的条件函数。

---

## 设计思路

**策略模式（Strategy Pattern）**：`ConditionalPromptSelector` 是策略模式的体现——提示选择策略（按条件选择）与提示本身分离。调用者只需调用 `getPrompt(llm)`，不需要知道内部的选择逻辑。

**函数式条件的优势**：条件是 `(llm: BaseLanguageModelInterface) => boolean` 函数，而非枚举值。这带来了极大的灵活性，可以检查模型名称、自定义属性、组合条件等任意逻辑。

---

## 与其他文件的关系

| 依赖文件 | 关系说明 |
|---|---|
| `../language_models/chat_models.js` | 提供 `BaseChatModel` 类型，用于 `isChatModel` 类型守卫 |
| `../language_models/base.js` | 提供 `BaseLanguageModelInterface`，选择器方法的参数类型 |
| `../language_models/llms.js` | 提供 `BaseLLM` 类型，用于 `isLLM` 类型守卫 |
| `../prompts/base.js` | 提供 `BasePromptTemplate`，提示模板的基类 |
| `../utils/types/index.js` | 提供 `PartialValues` 类型 |

---

## 使用示例

```typescript
import { ConditionalPromptSelector, isLLM, isChatModel } from "@langchain/core/example_selectors/conditional";
import { PromptTemplate, ChatPromptTemplate } from "@langchain/core/prompts";

// 为 LLM 和 Chat Model 分别定义提示
const llmPrompt = PromptTemplate.fromTemplate(
  "Answer the question based on context:\n\nContext: {context}\n\nQuestion: {question}\nAnswer:"
);
const chatPrompt = ChatPromptTemplate.fromMessages([
  ["system", "Answer questions based on the provided context."],
  ["human", "Context: {context}\n\nQuestion: {question}"],
]);

// 创建条件选择器
const promptSelector = new ConditionalPromptSelector(
  llmPrompt,  // 默认提示
  [
    [isChatModel, chatPrompt],  // Chat Model 使用聊天提示
  ]
);

// 根据 llm 类型自动选择
const prompt = promptSelector.getPrompt(openAILlm);  // 返回 llmPrompt
const chatPromptResult = promptSelector.getPrompt(gpt4Chat);  // 返回 chatPrompt

// 多条件优先级示例
const multiSelector = new ConditionalPromptSelector(
  defaultPrompt,
  [
    [llm => llm.modelName === "claude-3-opus", claudeOpusPrompt],  // 最具体
    [isChatModel, genericChatPrompt],                               // 次之
    [isLLM, genericLLMPrompt],                                      // 最通用
  ]
);
```
