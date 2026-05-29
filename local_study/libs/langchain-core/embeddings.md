# embeddings.ts — Embedding 模型抽象基类

## 概述

`embeddings.ts` 定义了 LangChain 中 Embedding 模型的抽象接口和基类。Embedding 将文本转换为高维向量，是语义搜索、向量数据库和相似度计算的基础。

---

## 类型：`EmbeddingsParams`

```typescript
export type EmbeddingsParams = AsyncCallerParams;
```

Embedding 模型的参数类型，完全复用 `AsyncCallerParams`（`maxConcurrency`、`maxRetries`、`onFailedAttempt`）。这意味着每个 Embedding 实例内置了并发控制和重试能力。

---

## 接口：`EmbeddingsInterface<TOutput>`

```typescript
export interface EmbeddingsInterface<TOutput = number[]> {
  embedDocuments(documents: string[]): Promise<TOutput[]>;
  embedQuery(document: string): Promise<TOutput>;
}
```

Embedding 的核心接口，泛型 `TOutput` 默认为 `number[]`（普通浮点数向量）：

- **`embedDocuments`**：批量向量化多个文档
- **`embedQuery`**：向量化单个查询（通常与 `embedDocuments` 使用不同的 instruction，以匹配检索场景）

---

## 抽象类：`Embeddings<TOutput>`

```typescript
export abstract class Embeddings<TOutput = number[]>
  implements EmbeddingsInterface<TOutput>
{
  caller: AsyncCaller;

  constructor(params: EmbeddingsParams) {
    this.caller = new AsyncCaller(params ?? {});
  }

  abstract embedDocuments(documents: string[]): Promise<TOutput[]>;
  abstract embedQuery(document: string): Promise<TOutput>;
}
```

所有 Embedding 实现的基类：

- **`caller`**：内置的 `AsyncCaller` 实例，子类应通过 `this.caller.call()` 或 `this.caller.fetch()` 发起 API 请求，自动获得并发控制和重试能力
- 两个抽象方法由具体实现类（如 `OpenAIEmbeddings`）提供

---

## 为什么 `embedDocuments` 和 `embedQuery` 分开？

不同 Embedding 提供商可能对文档和查询使用不同的处理策略：
- **Cohere**：有 `input_type: "search_document"` 和 `input_type: "search_query"` 的区别
- **某些模型**：对查询添加特定前缀（如 `"Represent this sentence for searching: "`）
- **优化**：文档 embedding 可以预计算并缓存，查询 embedding 是实时的

---

## 与其他文件的关系

- **`utils/async_caller.ts`**：`AsyncCaller` 为所有 API 调用提供并发控制和重试。
- **`vectorstores.ts`**：`VectorStore` 依赖 `EmbeddingsInterface` 将文本转换为向量。
- **各集成包**（`@langchain/openai`、`@langchain/cohere` 等）：实现 `Embeddings` 基类提供具体的向量化能力。
