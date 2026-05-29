# indexing 模块总览

## 模块职责

`indexing` 模块实现了 LangChain 的**智能文档同步与索引管理系统**。它解决了一个关键的工程问题：如何在数据源持续变化的情况下，高效地保持向量数据库与数据源同步，同时避免重复计算和嵌入浪费。

核心价值：
- **避免重复索引**：未变更的文档不会重新计算嵌入向量
- **检测文档变更**：自动识别新增、更新、删除的文档
- **支持增量同步**：无需全量重建，只处理变化的部分

---

## 模块架构

```
indexing/
├── record_manager.ts  # 记录管理器接口和抽象基类
└── base.ts            # 核心索引引擎（index() 函数和 _HashedDocument）
```

### 系统架构图

```
数据源
(BaseDocumentLoader | Document[])
    │
    ▼
┌────────────────────────────────────────────────────────────┐
│  index() 函数 (base.ts)                                    │
│                                                            │
│  ┌─────────────────┐     ┌─────────────────────────────┐  │
│  │ _HashedDocument │     │  RecordManagerInterface     │  │
│  │ 文档 → 哈希UID  │────→│  记录"哪些文档已索引"       │  │
│  └─────────────────┘     │  记录"上次更新时间"          │  │
│                           │  记录"属于哪个数据源"        │  │
│                           └─────────────────────────────┘  │
│         ↓ 新文档/变更文档                                  │
│  ┌─────────────────┐                                       │
│  │  VectorStore    │  (addDocuments / delete)              │
│  └─────────────────┘                                       │
└────────────────────────────────────────────────────────────┘
    │
    ▼
IndexingResult
{ numAdded, numDeleted, numUpdated, numSkipped }
```

---

## 各文件职责对比

### record_manager.ts（记录追踪层）

- **角色**：索引系统的"数据库"，追踪所有已索引文档的状态
- **核心抽象**：`RecordManagerInterface`（接口）、`RecordManager`（抽象类）
- **关键操作**：`exists(keys)`、`update(keys)`、`listKeys(options)`、`deleteKeys(keys)`
- **实现者**：`InMemoryRecordManager`、`PostgresRecordManager`、`SQLiteRecordManager` 等

### base.ts（索引引擎层）

- **角色**：索引逻辑的实际执行者，协调文档哈希、记录管理器、向量数据库
- **核心组件**：`_HashedDocument`（哈希文档）、`index()`（核心函数）
- **工具函数**：`_batch`、`_deduplicateInOrder`、`_getSourceIdAssigner`

### 两文件的关系

`base.ts` 是**消费者**，`record_manager.ts` 是**提供者**：`index()` 函数通过 `RecordManagerInterface` 接口调用记录管理器，不关心底层存储实现（SQL、Redis 等）。

---

## 关键算法：时间戳驱动的增量同步

```
T₀ = recordManager.getTime()    ← 索引开始时间

for each 文档:
  hash = sha256(content + metadata)
  uid = uuid5(hash)

  if exists(uid):
    if !forceUpdate:
      只更新时间戳 → numSkipped++  ← 跳过
      continue

  addToVectorStore(uid, doc)     ← 新增或更新
  update(uid, { time: T₀ })     ← 标记"本次处理了"

清理阶段:
  旧文档 = listKeys({ before: T₀ })  ← 时间戳 < T₀ = 本次未处理
  delete(旧文档)                      ← 从向量库和记录中清除
```

**核心洞察**：时间戳 `T₀` 将所有文档分为两类：
- 时间戳 ≥ T₀：本次索引会话处理过（保留）
- 时间戳 < T₀：未被本次索引会话触碰（可能是已删除的旧文档，清理）

---

## 继承体系

```
Serializable (load/serializable.ts)
└── RecordManager (record_manager.ts)  [抽象类]
    ├── InMemoryRecordManager            [内存实现，用于测试]
    ├── PostgresRecordManager            [PostgreSQL 实现]
    └── SQLiteRecordManager              [SQLite 实现]

_HashedDocument (base.ts)               [内部类，不继承基类]
implements HashedDocumentInterface
```

---

## 使用场景

| 场景 | 推荐配置 |
|------|---------|
| 首次建库 | `cleanup: undefined`（不删除旧数据）或 `cleanup: "full"` |
| 数据源按文件/URL 更新 | `cleanup: "incremental"`, `sourceIdKey: "source"` |
| 整体数据集替换 | `cleanup: "full"` |
| 更换嵌入模型后重建 | `forceUpdate: true`, `cleanup: "full"` |
| 只增量追加新文档 | `cleanup: undefined`（只添加不删除） |

---

## 文件阅读建议

1. 先读 `record_manager.ts`——理解记录追踪接口（6 个方法），以及 `UpdateOptions` 和 `ListKeyOptions` 的语义
2. 再读 `base.ts`——理解 `_HashedDocument.calculateHashes()` 的哈希机制，以及 `index()` 函数的完整处理流程
3. 特别关注 `cleanup: "incremental"` vs `cleanup: "full"` 的实现差异，这是理解模块精髓的关键
