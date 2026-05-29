# chunk_array.ts — 数组分块工具

## 概述

`utils/chunk_array.ts` 提供一个将数组按固定大小分割为多个子数组的工具函数。

---

## 函数：`chunkArray<T>(arr, chunkSize): T[][]`

```typescript
export const chunkArray = <T>(arr: T[], chunkSize: number) =>
  arr.reduce((chunks, elem, index) => {
    const chunkIndex = Math.floor(index / chunkSize);
    const chunk = chunks[chunkIndex] || [];
    chunks[chunkIndex] = chunk.concat([elem]);
    return chunks;
  }, [] as T[][]);
```

**参数**：
- `arr`：待分割的原始数组
- `chunkSize`：每个子数组的最大长度

**返回**：二维数组，每个子数组长度不超过 `chunkSize`（最后一个子数组可能更短）。

**示例**：
```typescript
chunkArray([1, 2, 3, 4, 5], 2)
// 返回：[[1, 2], [3, 4], [5]]

chunkArray(["a", "b", "c", "d"], 3)
// 返回：[["a", "b", "c"], ["d"]]
```

---

## 实现分析

使用 `Array.reduce` 实现，通过 `Math.floor(index / chunkSize)` 计算每个元素所属的子数组索引，避免了循环中的边界条件处理。

---

## 主要用途

批量 Embedding 处理：大型文档集合的向量化通常需要批量调用 API（受 API 单次请求的 batch size 限制）：

```typescript
const batches = chunkArray(documents, 100); // 每批 100 个文档
for (const batch of batches) {
  const embeddings = await embeddingModel.embedDocuments(batch);
  // 处理每批结果...
}
```

---

## 与其他文件的关系

- **`embeddings.ts`**（间接）：Embedding 实现类使用此函数进行批量处理。
- **各向量数据库集成**：批量写入操作使用此函数控制每次写入的文档数量。
