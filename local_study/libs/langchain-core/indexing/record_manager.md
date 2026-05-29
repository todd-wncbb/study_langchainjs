# indexing/record_manager.ts 详解

## 概述

`indexing/record_manager.ts` 定义了**记录管理器（Record Manager）的接口和抽象基类**。记录管理器是索引系统的"记忆"——它跟踪哪些文档已经被索引过、索引时间是什么，以及文档属于哪个数据源（source group）。

没有记录管理器，索引系统就无法判断：
- 哪些文档是新增的（需要添加到向量数据库）
- 哪些文档没有变化（可以跳过，避免重复索引）
- 哪些文档已经被删除（需要从向量数据库清除）

---

## 核心接口设计

### `UUIDV5_NAMESPACE` 常量

```typescript
export const UUIDV5_NAMESPACE = "10f90ea3-90a4-4962-bf75-83a0f3c1c62a";
```

一个固定的 UUID，用作 UUID v5 哈希的命名空间。UUID v5 是基于名称的确定性 UUID：相同的输入总是产生相同的输出，这正是索引系统所需要的——文档内容不变，其 UID 就不变。此常量由 `base.ts` 中的 `_HashedDocument` 使用。

---

### `UpdateOptions` 类型

```typescript
export type UpdateOptions = {
  groupIds?: (string | null)[];
  timeAtLeast?: number;
};
```

- `groupIds`：文档所属的 source group ID 数组（与 keys 一一对应）。增量清理时通过 group ID 找到需要删除的旧文档。
- `timeAtLeast`：只有当记录管理器的当前时间 ≥ 此值时才更新（防止时间回退导致的逻辑错误）。

---

### `ListKeyOptions` 类型

```typescript
export type ListKeyOptions = {
  before?: number;
  after?: number;
  groupIds?: (string | null)[];
  limit?: number;
};
```

`listKeys()` 方法的过滤选项，支持按时间范围、groupId、数量的组合过滤，是实现清理逻辑的核心查询接口。

---

### `RecordManagerInterface` 接口（核心契约）

```typescript
export interface RecordManagerInterface {
  createSchema(): Promise<void>;
  getTime(): Promise<number>;
  update(keys: string[], updateOptions: UpdateOptions): Promise<void>;
  exists(keys: string[]): Promise<boolean[]>;
  listKeys(options: ListKeyOptions): Promise<string[]>;
  deleteKeys(keys: string[]): Promise<void>;
}
```

这 6 个方法构成了记录管理器的完整 API 契约。

---

### `RecordManager` 抽象类

```typescript
export abstract class RecordManager
  extends Serializable
  implements RecordManagerInterface
{
  lc_namespace = ["langchain", "recordmanagers"];
  // 所有方法均为 abstract
}
```

继承 `Serializable`（支持序列化）并实现接口，提供标准化的基类。继承 `Serializable` 使记录管理器可以被序列化到 LangChain 配置文件中，方便在 LangServe 应用中保存和加载配置。

---

## 关键方法详解

### `createSchema()` — 初始化存储结构

在首次使用记录管理器之前调用，负责初始化底层存储（如创建数据库表）。不同实现的具体操作差异很大：SQL 实现会创建表，内存实现可能是 no-op。

### `getTime()` — 获取权威时间戳

返回记录管理器的**当前时间戳**（Unix 时间戳）。为什么不直接用 `Date.now()`？

1. **分布式一致性**：多进程同时运行时，应以数据库服务器时间为准（而非各自的本地时间）
2. **可测试性**：在测试中可以注入可控的时间
3. **原子性**：`indexStartDt = await recordManager.getTime()` 获取一次时间，用于标记本次索引会话的开始，保证清理逻辑的一致性

### `update()` — 记录或更新文档的索引状态

将指定的 keys（文档 UID）标记为"已在当前时间被处理"，并可选地关联 groupId（数据源标识）。核心语义是 **upsert 操作**——如果 key 不存在则插入，已存在则更新时间戳。

### `exists()` — 批量检查文档是否已索引

输入 key 数组，返回等长的布尔数组，表示每个 key 是否已在记录管理器中存在。这是避免重复索引的关键检查：如果文档哈希没变（key 不变），且记录已存在，则跳过索引。

### `listKeys()` — 按条件列出历史记录

返回符合条件的文档 UID 列表。在清理场景中的关键用法：
- **增量清理**：`listKeys({ before: indexStartDt, groupIds: seenSourceIds })` — 找出"属于这些数据源、但在本次索引开始之前最后更新"的文档
- **全量清理**：`listKeys({ before: indexStartDt, limit: 1000 })` — 找出"在本次索引开始之前最后更新的所有文档"

### `deleteKeys()` — 从记录中删除

从记录管理器中删除指定 keys，通常与向量数据库的删除操作配合使用（同步清理）。

---

## 设计思路

### 时间戳驱动的增量更新

记录管理器的核心机制是基于时间戳的增量追踪：

```
索引开始 → T₀ = getTime()

for 每个文档:
  update(uid, { timeAtLeast: T₀ })  // 标记此文档在 T₀ 之后被处理

索引完成后:
  listKeys({ before: T₀ })  // 时间戳 < T₀ 的记录 = 本次未处理 = 应删除
```

这种设计优雅地解决了"如何找出已删除的文档"问题——未被本次索引会话更新的记录就是被删除的文档。

---

## 与其他文件的关系

| 关系方向 | 文件 | 说明 |
|---|---|---|
| 依赖 | `../load/serializable.js` | 提供 `Serializable` 基类，支持序列化 |
| 被使用 | `indexing/base.ts` | `index()` 函数接收 `RecordManagerInterface` 参数 |
| 具体实现（外部包） | `InMemoryRecordManager`、`PostgresRecordManager`、`SQLiteRecordManager` | 各种底层存储实现 |

---

## 使用示例：实现内存版记录管理器

```typescript
import { RecordManager, UpdateOptions, ListKeyOptions } from "@langchain/core/indexing/record_manager";

class InMemoryRecordManager extends RecordManager {
  lc_namespace = ["my_org", "record_managers", "memory"];
  private records = new Map<string, { time: number; groupId: string | null }>();

  async createSchema(): Promise<void> {} // 内存版无需 schema

  async getTime(): Promise<number> { return Date.now(); }

  async update(keys: string[], options?: UpdateOptions): Promise<void> {
    const now = await this.getTime();
    const time = options?.timeAtLeast ? Math.max(now, options.timeAtLeast) : now;
    keys.forEach((key, i) => {
      this.records.set(key, { time, groupId: options?.groupIds?.[i] ?? null });
    });
  }

  async exists(keys: string[]): Promise<boolean[]> {
    return keys.map(key => this.records.has(key));
  }

  async listKeys(options?: ListKeyOptions): Promise<string[]> {
    let entries = [...this.records.entries()];
    if (options?.before !== undefined)
      entries = entries.filter(([, v]) => v.time < options.before!);
    if (options?.groupIds) {
      const groupSet = new Set(options.groupIds);
      entries = entries.filter(([, v]) => groupSet.has(v.groupId));
    }
    if (options?.limit) entries = entries.slice(0, options.limit);
    return entries.map(([key]) => key);
  }

  async deleteKeys(keys: string[]): Promise<void> {
    keys.forEach(key => this.records.delete(key));
  }
}
```
