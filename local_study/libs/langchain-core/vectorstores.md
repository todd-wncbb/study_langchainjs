# vectorstores.ts — 向量数据库抽象

## 概述

`vectorstores.ts` 定义了向量数据库（Vector Store）的完整抽象层，包括接口定义、抽象基类、检索器（Retriever）实现，以及 MMR（Maximal Marginal Relevance）搜索支持。

---

## 核心类型

### `MaxMarginalRelevanceSearchOptions<FilterType>`

```typescript
export type MaxMarginalRelevanceSearchOptions<FilterType> = {
  k: number;          // 返回文档数量
  fetchK?: number;    // MMR 候选池大小
  lambda?: number;    // 相关性/多样性平衡系数 [0-1]
  filter?: FilterType;
};
```

### `VectorStoreRetrieverInput<V>`

```typescript
export type VectorStoreRetrieverInput<V extends VectorStoreInterface> =
  BaseRetrieverInput & (
    | { vectorStore: V; k?: number; filter?: V["FilterType"]; searchType?: "similarity" }
    | { vectorStore: V; k?: number; filter?: V["FilterType"]; searchType: "mmr"; searchKwargs?: VectorStoreRetrieverMMRSearchKwargs }
  );
```

---

## `VectorStoreRetriever<V>` 类

```typescript
export class VectorStoreRetriever<V extends VectorStoreInterface = VectorStoreInterface>
  extends BaseRetriever
  implements VectorStoreRetrieverInterface
```

将 `VectorStore` 适配为 `BaseRetriever` 接口，使向量数据库可以作为链中的检索步骤使用。

### 核心方法：`_getRelevantDocuments(query, runManager?)`

```typescript
async _getRelevantDocuments(query, runManager?) {
  if (this.searchType === "mmr") {
    return this.vectorStore.maxMarginalRelevanceSearch(query, { k, filter, ...searchKwargs });
  }
  return this.vectorStore.similaritySearch(query, this.k, this.filter);
}
```

根据 `searchType` 选择相似度搜索或 MMR 搜索。

---

## `VectorStoreInterface` 接口

定义向量数据库必须实现的完整接口：

| 方法 | 说明 |
|------|------|
| `addVectors(vectors, documents)` | 存储预计算的向量+文档对 |
| `addDocuments(documents)` | 嵌入并存储文档 |
| `delete(_params?)` | 删除文档 |
| `similaritySearchVectorWithScore(query, k, filter?)` | 向量相似度搜索，返回 (文档, 分数) 对 |
| `similaritySearch(query, k?, filter?, callbacks?)` | 文本相似度搜索 |
| `similaritySearchWithScore(query, k?, filter?)` | 文本相似度搜索（含分数） |
| `maxMarginalRelevanceSearch?(query, options, callbacks?)` | MMR 搜索（可选） |
| `asRetriever(...)` | 创建检索器实例 |

---

## 抽象类：`VectorStore`

```typescript
export abstract class VectorStore extends Serializable implements VectorStoreInterface {
  declare FilterType: object | string;
  lc_namespace = ["langchain", "vectorstores", this._vectorstoreType()];
  embeddings: EmbeddingsInterface;
  ...
}
```

提供 `similaritySearch` 和 `similaritySearchWithScore` 的默认实现（通过调用 `embeddings.embedQuery` 后调用 `similaritySearchVectorWithScore`），子类只需实现向量层面的搜索。

### `asRetriever(kOrFields?, filter?, callbacks?, tags?, metadata?, verbose?)`

灵活地创建 `VectorStoreRetriever`，支持直接传 `k` 值或传配置对象：

```typescript
// 简单用法
const retriever = vectorStore.asRetriever(4);

// 完整配置
const retriever = vectorStore.asRetriever({
  k: 10,
  searchType: "mmr",
  searchKwargs: { lambda: 0.7 },
  filter: { category: "tech" },
});
```

---

## `SaveableVectorStore` 抽象类

```typescript
export abstract class SaveableVectorStore extends VectorStore {
  abstract save(directory: string): Promise<void>;
  static load(_directory, _embeddings): Promise<SaveableVectorStore> { throw new Error("Not implemented"); }
}
```

扩展了 `VectorStore`，添加了本地文件系统持久化能力。

---

## 与其他文件的关系

- **`embeddings.ts`**：`VectorStore` 依赖 `EmbeddingsInterface`。
- **`load/serializable.ts`**：`VectorStore` 继承 `Serializable`。
- **`utils/math.ts`**：`maximalMarginalRelevance` 函数在具体实现中使用。
- **`retrievers/index.ts`**：`VectorStoreRetriever` 继承 `BaseRetriever`。
