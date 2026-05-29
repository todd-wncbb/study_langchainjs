# example_selectors/base.ts 详解

## 概述

`example_selectors/base.ts` 定义了**示例选择器（Example Selector）的抽象基类**。示例选择器用于 Few-shot Prompting（少样本提示）场景：从一组预先准备好的示例中，动态地选择最适合当前输入的若干示例，加入提示词上下文。

与固定示例不同，动态示例选择器可以根据查询内容、token 预算等条件灵活决定展示哪些示例，从而在有限的上下文窗口内最大化示例的有效性。

---

## 核心类分析

### `BaseExampleSelector` 抽象类

```typescript
export abstract class BaseExampleSelector extends Serializable {
  lc_namespace = ["langchain_core", "example_selectors", "base"];

  abstract addExample(example: Example): Promise<void | string>;

  abstract selectExamples(input_variables: Example): Promise<Example[]>;
}
```

继承 `Serializable`，提供序列化支持（例如持久化一个已经训练好的语义相似度选择器）。定义了两个抽象方法：

#### `addExample(example)` — 添加示例

```typescript
abstract addExample(example: Example): Promise<void | string>;
```

向选择器的示例库中添加一个新示例。返回值可以是 `void`（不返回）或 `string`（如添加到向量数据库后返回文档 ID）。

`Example` 类型来自 `../prompts/base.js`，本质上是 `Record<string, string>`——键值对形式的提示变量，如 `{ input: "happy", output: "sad" }`。

异步设计是因为某些实现需要将示例向量化后存入数据库（如 `SemanticSimilarityExampleSelector`）。

#### `selectExamples(input_variables)` — 选择示例

```typescript
abstract selectExamples(input_variables: Example): Promise<Example[]>;
```

根据当前输入变量，从示例库中选择最合适的若干示例。不同子类的选择策略不同：
- `LengthBasedExampleSelector`：基于剩余 token 预算贪心选择
- `SemanticSimilarityExampleSelector`：基于向量语义相似度选择最相关的示例

---

## 设计思路

**为什么继承 `Serializable` 而非 `Runnable`？**

示例选择器是**有状态的**（持有示例库），不是无状态的变换函数。它不需要 Runnable 的管道组合能力，但需要 Serializable 的序列化能力（将选择器配置和示例库持久化）。

**接口的简洁性**

只有两个方法：`addExample`（写入）和 `selectExamples`（读取）。与存储系统的写/读接口一一对应，非常直观。

**`Example` 类型的选择**

使用 `Example`（即 `Record<string, string>`）而非更复杂的类型，保持了与提示模板变量格式的一致性：示例的键就是提示模板的变量名（如 `input`、`output`、`question`、`answer`）。

---

## 与其他文件的关系

| 关系方向 | 文件 | 说明 |
|---|---|---|
| 依赖 | `../load/serializable.js` | 提供 `Serializable` 基类 |
| 依赖 | `../prompts/base.js` | 提供 `Example` 类型（`Record<string, string>`） |
| 被继承 | `length_based.ts` | 基于长度的示例选择器 |
| 被继承 | `semantic_similarity.ts` | 基于语义相似度的示例选择器 |
| 被使用 | `prompts/few_shot.ts`（langchain 包） | `FewShotPromptTemplate` 持有一个 `BaseExampleSelector` 实例 |

---

## 典型使用模式

```typescript
// 示例选择器通常与 FewShotPromptTemplate 配合使用
import { FewShotPromptTemplate } from "@langchain/core/prompts";

const exampleSelector = new MyExampleSelector(...);

const dynamicPrompt = new FewShotPromptTemplate({
  exampleSelector,          // 使用动态选择器而非固定示例列表
  examplePrompt,            // 每个示例的格式化模板
  prefix: "...",
  suffix: "Input: {input}\nOutput:",
  inputVariables: ["input"],
});

// 每次调用时，动态选择最合适的示例
const result = await dynamicPrompt.format({ input: "rainy" });
```
