# example_selectors/length_based.ts 详解

## 概述

`example_selectors/length_based.ts` 实现了**基于长度限制的示例选择器**。它解决了少样本提示（Few-shot Prompting）中的一个实际问题：当输入本身已经很长时，少样本示例占用的 token 空间应该减少；当输入很短时，可以添加更多示例来帮助模型理解任务。

这是一种"自适应"的示例选择策略：根据当前输入的长度，动态决定能塞下多少个示例，保持总 token 数不超过 `maxLength`。

---

## 核心类与接口分析

### `LengthBasedExampleSelectorInput` 接口

```typescript
export interface LengthBasedExampleSelectorInput {
  examplePrompt: PromptTemplate;
  maxLength?: number;
  getTextLength?: (text: string) => number;
}
```

- `examplePrompt`：用于格式化示例的提示模板（如 `"Input: {input}\nOutput: {output}"`）
- `maxLength`：允许的最大文本长度（词数/token 数近似），默认 2048
- `getTextLength`：自定义长度计算函数，默认按空格和换行分词计数

---

### `LengthBasedExampleSelector` 类

关键属性：
- `examples`：示例数组
- `exampleTextLengths`：与 `examples` 索引对齐的预计算长度缓存
- `maxLength`：最大长度限制

---

## 关键方法详解

### `getLengthBased` — 默认长度计算函数

```typescript
function getLengthBased(text: string): number {
  return text.split(/\n| /).length;
}
```

按空格和换行符分词，返回词数。这是对 token 数量的粗略近似，对英文文本合理。如果需要更精确的计数，可以通过 `getTextLength` 参数注入自定义函数（如 GPT tokenizer）。

---

### `addExample` — 添加示例并预计算长度

```typescript
async addExample(example: Example): Promise<void> {
  this.examples.push(example);
  const stringExample = await this.examplePrompt.format(example);
  this.exampleTextLengths.push(this.getTextLength(stringExample));
}
```

**关键设计**：添加示例时，**立即预计算并缓存**该示例格式化后的文本长度到 `exampleTextLengths` 数组中。这避免了在 `selectExamples` 时重复格式化和计算长度，是一种预计算缓存优化。`exampleTextLengths[i]` 对应 `examples[i]` 的长度，两个数组保持索引同步。

---

### `selectExamples` — 贪心选择示例

```typescript
async selectExamples(inputVariables: Example): Promise<Example[]> {
  const inputs = Object.values(inputVariables).join(" ");
  let remainingLength = this.maxLength - this.getTextLength(inputs);
  let i = 0;
  const examples: Example[] = [];

  while (remainingLength > 0 && i < this.examples.length) {
    const newLength = remainingLength - this.exampleTextLengths[i];
    if (newLength < 0) {
      break;
    } else {
      examples.push(this.examples[i]);
      remainingLength = newLength;
    }
    i += 1;
  }

  return examples;
}
```

**算法逻辑**：

1. 计算输入变量本身的长度：`Object.values(inputVariables).join(" ")`
2. 可用剩余长度 = `maxLength - 输入长度`
3. **贪心遍历**：按顺序尝试添加每个示例，如果加上该示例后超出剩余长度，立即停止
4. 返回已选择的示例（遇到第一个装不下的示例就停止，不会跳过去尝试更短的后续示例）

**贪心策略的局限**：如果第 3 个示例很长，而第 4、5 个示例很短，贪心算法会因为第 3 个装不下就停止，错过了第 4、5 个。但这种简单贪心在实践中通常已经够用。

---

### `fromExamples` — 静态工厂方法

```typescript
static async fromExamples(
  examples: Example[],
  args: LengthBasedExampleSelectorInput
) {
  const selector = new LengthBasedExampleSelector(args);
  await Promise.all(examples.map((eg) => selector.addExample(eg)));
  return selector;
}
```

便捷的工厂方法，一次性创建并填充示例，使用 `Promise.all` 并行添加所有示例。

---

## 设计思路

**为什么用词数而不是 token 数？**

精确的 token 计数需要调用 tokenizer（通常需要下载模型），对于客户端和轻量场景开销较大。词数是一个合理的近似——对于 GPT 系列模型，1 个词大约对应 1-2 个 token。如果精度至关重要，可以通过 `getTextLength` 参数注入精确计数函数：

```typescript
import { encode } from "gpt-tokenizer";
const selector = new LengthBasedExampleSelector({
  examplePrompt,
  maxLength: 2048,
  getTextLength: (text) => encode(text).length,
});
```

**预计算缓存的意义**：`exampleTextLengths` 数组将每次 `selectExamples` 的格式化成本分摊到 `addExample` 时，对于频繁调用 `selectExamples` 的场景（如处理大量查询），性能收益显著。

---

## 与其他文件的关系

| 依赖文件 | 关系说明 |
|---|---|
| `./base.js` | 继承 `BaseExampleSelector` |
| `../prompts/base.js` | 提供 `Example` 类型 |
| `../prompts/prompt.js` | 提供 `PromptTemplate`（格式化示例用） |

---

## 使用示例

```typescript
import { LengthBasedExampleSelector } from "@langchain/core/example_selectors/length_based";
import { PromptTemplate } from "@langchain/core/prompts";
import { FewShotPromptTemplate } from "langchain/prompts";

const examplePrompt = PromptTemplate.fromTemplate(
  "Input: {input}\nOutput: {output}"
);

const selector = await LengthBasedExampleSelector.fromExamples(
  [
    { input: "happy", output: "sad" },
    { input: "tall", output: "short" },
    { input: "energetic", output: "lethargic" },
    { input: "sunny", output: "gloomy" },
    { input: "windy", output: "calm" },
  ],
  { examplePrompt, maxLength: 25 }
);

// 短输入：有更多空间，选择更多示例
const examples1 = await selector.selectExamples({ adjective: "big" });
// 可能返回 3-4 个示例

// 长输入：空间不足，选择更少示例
const examples2 = await selector.selectExamples({
  adjective: "big and huge and massive and large and gigantic"
});
// 可能只返回 1-2 个示例

// 在 FewShotPromptTemplate 中使用
const dynamicPrompt = new FewShotPromptTemplate({
  exampleSelector: selector,
  examplePrompt,
  prefix: "Give the antonym of every input",
  suffix: "Input: {adjective}\nOutput:",
  inputVariables: ["adjective"],
});
```
