# math.ts — 向量数学工具

## 概述

`utils/math.ts` 提供向量和矩阵运算工具，主要用于 Embedding 向量的相似度计算和文档检索。

---

## 核心函数

### `matrixFunc(X, Y, func): number[][]`

```typescript
export function matrixFunc(
  X: number[][],
  Y: number[][],
  func: (xVector: number[], yVector: number[]) => number
): number[][]
```

对两个矩阵进行**行间逐对**函数计算：对 X 中的每一行和 Y 中的每一行，计算 `func(x_row, y_row)`，结果组成一个 `X.length × Y.length` 的矩阵。

**边界处理**：如果任一矩阵为空或列数不匹配，返回空矩阵 `[[]]` 或抛出错误。计算结果中的 `NaN` 被替换为 `0`。

---

### `cosineSimilarity(X, Y): number[][]`

```typescript
export function cosineSimilarity(X: number[][], Y: number[][]): number[][]
```

计算余弦相似度矩阵。值域 `[-1, 1]`，值越接近 1 表示越相似。

用于向量数据库检索：将查询向量与所有文档向量进行余弦相似度计算，找出最相关的文档。

---

### `innerProduct(X, Y): number[][]`

```typescript
export function innerProduct(X: number[][], Y: number[][]): number[][]
```

计算内积（点积）矩阵。与余弦相似度类似，但不归一化（适合已归一化的向量）。

---

### `euclideanDistance(X, Y): number[][]`

```typescript
export function euclideanDistance(X: number[][], Y: number[][]): number[][]
```

计算欧氏距离矩阵。值越小表示越相似（与相似度语义相反）。

---

### `normalize(M, similarity?): number[][]`

```typescript
export function normalize(M: number[][], similarity = false): number[][]
```

将矩阵归一化到 `[0, 1]` 区间：
- `similarity = false`：除以最大值（普通归一化）
- `similarity = true`：`1 - val/max`（将小值转为高相似度）

---

### `maximalMarginalRelevance(queryEmbedding, embeddingList, lambda?, k?): number[]`

```typescript
export function maximalMarginalRelevance(
  queryEmbedding: number[] | number[][],
  embeddingList: number[][],
  lambda = 0.5,
  k = 4
): number[]
```

实现 **MMR（Maximal Marginal Relevance）算法**，用于在相关性和多样性之间取得平衡。

**算法步骤**：
1. 找到与查询最相似的文档，作为初始选择。
2. 循环直到选够 k 个文档：
   - 对未选文档 `i`，计算评分：`score = λ * sim(query, doc_i) - (1-λ) * max_sim(doc_i, selected)`
   - 选择评分最高的文档加入结果集。
3. 返回所选文档的索引列表。

**参数**：
- `lambda = 0.5`：平衡系数。`0` 最大化多样性，`1` 最大化相关性。
- `k = 4`：返回文档数量。

**应用场景**：向量数据库的 MMR 搜索（`VectorStore.maxMarginalRelevanceSearch`），避免检索结果过于相似。

---

## 内部辅助函数

### `argMax(array): { maxIndex, maxValue }`

在数组中找最大值的索引和值。空数组返回 `{ maxIndex: -1, maxValue: NaN }`。

### `matrixMaxVal(arrays): number`

返回二维数组中所有元素的最大值。

---

## 依赖关系

```typescript
import { cosine } from "./ml-distance/similarities.js";
import { innerProduct as innerProductDistance } from "./ml-distance/distances.js";
import { euclidean } from "./ml-distance-euclidean/euclidean.js";
```

内联了 `ml-distance` 和 `ml-distance-euclidean` 库的实现，避免外部依赖。

---

## 与其他文件的关系

- **`vectorstores.ts`**：`VectorStore` 实现类使用这里的 `maximalMarginalRelevance` 实现 MMR 搜索。
- **`embeddings.ts`**（间接）：Embedding 向量的计算结果输入这些函数进行相似度比较。
