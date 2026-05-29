# indexing/base.ts 详解

## 概述

`indexing/base.ts` 实现了 LangChain 的**智能文档索引引擎**——`index()` 函数。这是 langchain-core 中最复杂的单个函数，它解决了一个关键的工程问题：

> 如何高效地将文档数据源同步到向量数据库，同时避免重复索引、检测文档变更、清理已删除的文档？

在现实场景中，当数据源（网站、文档库、数据库）频繁更新时，每次全量重建向量数据库代价极高。`index()` 函数通过哈希去重和时间戳机制，实现了**增量同步**。

---

## 核心组件分析

### 1. `_HashedDocument` 类（内部实现）

```typescript
export class _HashedDocument implements HashedDocumentInterface {
  uid: string;
  hash_?: string;
  contentHash?: string;
  metadataHash?: string;
  pageContent: string;
  metadata: Metadata;
  private keyEncoder: HashKeyEncoder = sha256;
}
```

前缀下划线 `_` 表示这是**内部类**，不建议外部直接使用。它包装了文档并为其计算确定性哈希，是整个索引去重机制的核心。

#### `calculateHashes()` 方法（哈希计算流程）

```
SHA256(pageContent) → UUID v5 → contentHash
SHA256(JSON.stringify(metadata, sortedKeys)) → UUID v5 → metadataHash
SHA256(contentHash + metadataHash) → UUID v5 → hash_（综合哈希）

若 uid 为空：uid = hash_
```

元数据序列化时按键排序（`Object.keys(data).sort()`），保证对象键顺序不影响哈希结果。使用 SHA256 + UUID v5 双重哈希保证了确定性和唯一性。

禁止元数据包含 `hash_`、`content_hash`、`metadata_hash` 等保留键。

---

### 2. `CleanupMode` 类型与 `IndexOptions`

```typescript
export type CleanupMode = "full" | "incremental";
```

两种清理模式：
- `"full"`：全量清理——索引**完成后**，删除所有未被本次索引输出的旧文档
- `"incremental"`：增量清理——每处理完**一批**文档，立即删除该数据源的旧版本文档

关键配置项：
- `batchSize`：每批处理文档数，默认 100
- `sourceIdKey`：数据源标识键（增量清理必需，可以是元数据键名字符串或函数）
- `forceUpdate`：强制重新索引已存在的文档（更换嵌入模型时使用）

---

### 3. 工具函数

**`_batch<T>`**：将数组切分为等大小批次，防止一次性处理太多文档。

**`_deduplicateInOrder`**：批内去重，只保留哈希相同文档中的第一个，处理数据源中的重复文档。

**`_getSourceIdAssigner`**：将 `sourceIdKey`（字符串键名或函数）转换为统一的"根据文档获取 source ID"函数。

---

## 核心函数：`index()` 的去重/更新/删除逻辑

### 函数签名

```typescript
export async function index(args: IndexArgs): Promise<IndexingResult>
// 返回：{ numAdded, numDeleted, numUpdated, numSkipped }
```

### 完整处理流程

```
1. 参数验证
   └── incremental 模式必须提供 sourceIdKey

2. 加载文档
   └── docsSource 是 loader → await loader.load()
   └── docsSource 是数组 → 直接使用

3. 获取索引开始时间戳
   └── indexStartDt = await recordManager.getTime()

4. 分批处理（每批 batchSize 个文档）：
   a. 计算哈希：_HashedDocument.fromDocument(doc)
   b. 批内去重：_deduplicateInOrder(hashedDocs)
   c. 检查已存在：recordManager.exists(uids)

   d. 分类决策：
      ┌─ 已存在 && !forceUpdate → docsToUpdate（只更新时间戳，跳过重新索引）
      ├─ 已存在 && forceUpdate → seenDocs（重新写入向量库）
      └─ 不存在 → docsToIndex（新增）

   e. 更新已存在文档的时间戳：recordManager.update(docsToUpdate)
   f. 添加新/更新文档：vectorStore.addDocuments(docsToIndex)
   g. 更新所有文档的时间戳 + group：recordManager.update(allUids, { groupIds })

   h. 增量清理（if cleanup === "incremental"）：
      └── 找出"同源、时间戳 < indexStartDt"的旧文档 → 删除

5. 全量清理（if cleanup === "full"）：
   └── 批量找出所有"时间戳 < indexStartDt"的文档 → 删除

6. 返回统计结果
```

### 两种清理模式的对比

| 维度 | 增量清理（incremental） | 全量清理（full） |
|------|------------------------|-----------------|
| 清理时机 | 每批处理完立即清理 | 全部索引完后清理 |
| 重复内容窗口 | 极短（毫秒级） | 较长（整个索引过程） |
| 要求 | 必须提供 `sourceIdKey` | 无额外要求 |
| 适用场景 | 按数据源更新（如爬取单个页面） | 整体数据集替换 |

### `forceUpdate` 的处理逻辑

```typescript
if (docExists) {
  if (forceUpdate) {
    seenDocs.add(hashedDoc.uid);    // 标记：重新索引（更换嵌入模型的场景）
  } else {
    docsToUpdate.push(hashedDoc.uid); // 只更新时间戳，不重新索引
    return;
  }
}
```

`forceUpdate = true` 的典型使用场景：更换了嵌入模型后，文档内容没变（哈希相同，记录已存在），但需要用新模型重新生成向量，所以必须强制重新索引。

---

## 设计思路

### 哈希即 UID 的幂等性设计

文档的 UID 由其内容和元数据的哈希决定，这带来了**幂等性**——对同一文档多次调用 `index()`，只有第一次会真正执行向量化操作，后续调用会被跳过（`numSkipped` 增加）。只有变更的文档才会被重新向量化（昂贵操作），未变更的文档只是更新一个时间戳（廉价操作）。

### 为什么用时间戳而不是布尔标志？

使用"上次更新时间戳"而非"是否已索引"的布尔标志，使得清理逻辑非常优雅：
- `time < indexStartDt` = "在本次索引会话开始之前最后被处理" = "本次未被触碰的旧文档"
- 无需维护"本次索引集合"，无需在清理时遍历整个索引结果

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|---|---|
| `../utils/uuid/index.js` | 提供 `uuidv5` 确定性 UUID 生成 |
| `../vectorstores.js` | 提供 `VectorStore` 类型，执行实际的向量存储操作 |
| `./record_manager.js` | 提供 `RecordManagerInterface` 和 `UUIDV5_NAMESPACE` |
| `../utils/hash.js` | 提供 `sha256` 哈希函数 |
| `../documents/document.js` | 提供 `DocumentInterface`、`Document` |
| `../document_loaders/base.js` | 提供 `BaseDocumentLoader` |

---

## 使用示例

```typescript
import { index } from "@langchain/core/indexing";

// 全量清理模式：替换整个向量数据库内容
const result = await index({
  docsSource: loader,  // 或直接传 Document[] 数组
  recordManager,
  vectorStore,
  options: { cleanup: "full", batchSize: 100 },
});
// { numAdded: 150, numDeleted: 20, numUpdated: 0, numSkipped: 30 }

// 增量清理模式：按数据源精确更新
const result2 = await index({
  docsSource: newDocs,
  recordManager,
  vectorStore,
  options: {
    cleanup: "incremental",
    sourceIdKey: "source",  // 从 doc.metadata.source 获取数据源 ID
  },
});

// 强制更新（更换嵌入模型后）
const result3 = await index({
  docsSource: docs,
  recordManager,
  vectorStore,
  options: { forceUpdate: true, cleanup: "full" },
});
```
