# example_selectors/semantic_similarity.ts 详解

## 概述

`example_selectors/semantic_similarity.ts` 实现了**基于语义相似度的示例选择器**。这是最强大的示例选择策略之一：通过向量嵌入（Embeddings）和向量数据库（Vector Store），根据当前输入与示例池中每个示例的语义相似度，选出最相关的 k 个示例。

与 `LengthBasedExampleSelector`（按顺序贪心选择）不同，语义相似度选择器理解输入的含义，能找到最"语义相关"的示例。例如，当输入是"大型猫科动物"时，它能找到与"狮子"、"老虎"相关的示例，而不是与"苹果"相关的示例。

---

## 核心类与接口分析

### `SemanticSimilarityExampleSelectorInput<V>` 联合类型

```typescript
export type SemanticSimilarityExampleSelectorInput<V extends VectorStoreInterface> =
  | {
      vectorStore: V;
      k?: number;
      filter?: V["FilterType"];
      exampleKeys?: string[];
      inputKeys?: string[];
      vectorStoreRetriever?: never;
    }
  | {
      vectorStoreRetriever: VectorStoreRetrieverInterface<V>;
      exampleKeys?: string[];
      inputKeys?: string[];
      vectorStore?: never;
      k?: never;
      filter?: never;
    };
```

这是一个**判别联合类型**（Discriminated Union），提供两种互斥的配置方式：

**方式一（传入 `vectorStore`）**：内部会自动创建 retriever：`vectorStore.asRetriever({ k, filter })`

**方式二（传入 `vectorStoreRetriever`）**：直接使用已配置好的检索器，更灵活，可以使用自定义检索参数

使用 `never` 实现互斥：在方式一中，`vectorStoreRetriever` 类型为 `never`；在方式二中，`vectorStore`、`k`、`filter` 类型为 `never`，TypeScript 会在编译时阻止混用。

通用配置（两种方式都支持）：
- `exampleKeys`：只返回示例中的这些键（过滤输出字段）
- `inputKeys`：构建搜索查询时只使用输入的这些键

---

### 关键方法：`addExample`

```typescript
async addExample(example: Example): Promise<void> {
  const inputKeys = this.inputKeys ?? Object.keys(example);
  const stringExample = sortedValues(
    inputKeys.reduce((acc, key) => ({ ...acc, [key]: example[key] }), {} as Example)
  ).join(" ");

  await this.vectorStoreRetriever.addDocuments([
    new Document({
      pageContent: stringExample,  // 用于向量化的文本表示
      metadata: example,           // 完整示例数据（用于后续取回）
    }),
  ]);
}
```

**关键设计：示例即文档**

将示例存储为向量数据库中的文档是一个精妙的设计：
- `pageContent`：排序后拼接的文本，用于嵌入向量化
- `metadata`：完整的原始示例，用于 `selectExamples` 时取回

`sortedValues` 辅助函数按键排序后返回值，确保 `{ input: "happy", output: "sad" }` 和 `{ output: "sad", input: "happy" }` 生成相同的文本表示。

---

### 关键方法：`selectExamples`

```typescript
async selectExamples<T>(inputVariables: Record<string, T>): Promise<Example[]> {
  const inputKeys = this.inputKeys ?? Object.keys(inputVariables);
  const query = sortedValues(
    inputKeys.reduce((acc, key) => ({ ...acc, [key]: inputVariables[key] }), {})
  ).join(" ");

  const exampleDocs = await this.vectorStoreRetriever.invoke(query);

  const examples = exampleDocs.map((doc) => doc.metadata);
  if (this.exampleKeys) {
    return examples.map((example) =>
      (this.exampleKeys as string[]).reduce(
        (acc, key) => ({ ...acc, [key]: example[key] }),
        {}
      )
    );
  }
  return examples;
}
```

1. **构建查询文本**：与 `addExample` 中相同的方式——提取 `inputKeys` 对应的值，排序后拼接
2. **向量相似度检索**：`vectorStoreRetriever.invoke(query)` 在向量数据库中找 top-k 最相似的文档
3. **提取示例**：从检索到的文档的 `metadata` 中取回原始示例
4. **字段过滤**（可选）：如果设置了 `exampleKeys`，只保留指定字段

---

### 静态工厂方法：`fromExamples`

```typescript
static async fromExamples<C extends typeof VectorStore>(
  examples: Record<string, string>[],
  embeddings: Embeddings,
  vectorStoreCls: C,
  options: { k?: number; inputKeys?: string[] } & Parameters<C["fromTexts"]>[3] = {}
): Promise<SemanticSimilarityExampleSelector>
```

最常用的初始化方式：
1. 将所有示例转换为文本表示（排序键后拼接值）
2. 调用 `vectorStoreCls.fromTexts` 一次性批量嵌入所有示例，元数据存完整示例对象
3. 返回新创建的 `SemanticSimilarityExampleSelector`

---

## 设计思路

**为什么用 `vectorStoreRetriever` 而非直接持有 `vectorStore`？**

检索器（Retriever）比向量数据库（VectorStore）更高层：封装了 k、filter 等参数，统一了 `invoke(query) → Document[]` 的接口，并允许使用自定义检索器（如带重排序的检索器）。

**复用向量数据库基础设施**：这复用了整个向量数据库基础设施，无需为示例搜索单独构建一套系统。

---

## 与其他文件的关系

| 依赖文件 | 关系说明 |
|---|---|
| `./base.js` | 继承 `BaseExampleSelector` |
| `../embeddings.js` | 提供 `Embeddings` 类型（`fromExamples` 工厂方法参数） |
| `../vectorstores.js` | 提供 `VectorStore`、`VectorStoreInterface`、`VectorStoreRetrieverInterface` |
| `../prompts/base.js` | 提供 `Example` 类型 |
| `../documents/document.js` | 提供 `Document`，用于包装示例 |

---

## 使用示例

```typescript
import { SemanticSimilarityExampleSelector } from "@langchain/core/example_selectors/semantic_similarity";
import { OpenAIEmbeddings } from "@langchain/openai";
import { HNSWLib } from "@langchain/community/vectorstores/hnswlib";
import { FewShotPromptTemplate, PromptTemplate } from "@langchain/core/prompts";

// 创建选择器
const exampleSelector = await SemanticSimilarityExampleSelector.fromExamples(
  [
    { input: "happy", output: "sad" },
    { input: "tall", output: "short" },
    { input: "energetic", output: "lethargic" },
    { input: "sunny", output: "gloomy" },
    { input: "windy", output: "calm" },
  ],
  new OpenAIEmbeddings(),
  HNSWLib,
  { k: 1 }  // 每次只选 1 个最相似的示例
);

// 使用
const selected = await exampleSelector.selectExamples({ adjective: "rainy" });
// 返回与 "rainy" 语义最近的示例，可能是 { input: "sunny", output: "gloomy" }

// 在 FewShotPromptTemplate 中使用
const dynamicPrompt = new FewShotPromptTemplate({
  exampleSelector,
  examplePrompt: PromptTemplate.fromTemplate("Input: {input}\nOutput: {output}"),
  prefix: "Give the antonym of every input",
  suffix: "Input: {adjective}\nOutput:",
  inputVariables: ["adjective"],
});

// 使用 exampleKeys 过滤输出字段
const selectorWithFilter = await SemanticSimilarityExampleSelector.fromExamples(
  [
    { question: "What is AI?", answer: "...", difficulty: "easy" },
    { question: "Explain transformers", answer: "...", difficulty: "hard" },
  ],
  embeddings,
  MemoryVectorStore,
  {
    k: 2,
    exampleKeys: ["question", "answer"],  // 只返回 question 和 answer
    inputKeys: ["question"],              // 只用 question 字段做相似度搜索
  }
);
```
