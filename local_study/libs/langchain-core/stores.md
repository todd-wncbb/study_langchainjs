# stores.ts — 键值存储抽象

## 概述

`stores.ts` 定义了 LangChain 的键值存储抽象基类 `BaseStore`，以及内存实现 `InMemoryStore`。这套 API 是通用的键值存储接口，支持批量操作，适合存储消息历史、文档等各类数据。

---

## 抽象基类：`BaseStore<K, V>`

```typescript
export abstract class BaseStore<K, V> extends Serializable {
  abstract mget(keys: K[]): Promise<(V | undefined)[]>;
  abstract mset(keyValuePairs: [K, V][]): Promise<void>;
  abstract mdelete(keys: K[]): Promise<void>;
  abstract yieldKeys(prefix?: string): AsyncGenerator<K | string>;
}
```

**设计特点**：
- **批量操作**（`m` 前缀表示 multi）：所有操作都以数组形式处理，减少外部存储的网络往返次数
- **异步生成器**（`yieldKeys`）：惰性枚举键，适合大量键的场景
- **继承 `Serializable`**：存储实例可以被序列化（如将存储配置保存到链的序列化结果中）

---

## `InMemoryStore<T>` 类

```typescript
export class InMemoryStore<T = any> extends BaseStore<string, T> {
  lc_namespace = ["langchain", "storage"];

  protected store: Record<string, T> = {};
  ...
}
```

内存实现，使用普通对象（`Record<string, T>`）存储数据。键类型固定为 `string`，值类型为泛型 `T`。

### 方法

**`mget(keys): Promise<(T | undefined)[]>`**
```typescript
return keys.map((key) => this.store[key]);
```
批量获取，不存在的键返回 `undefined`。

**`mset(keyValuePairs): Promise<void>`**
```typescript
for (const [key, value] of keyValuePairs) {
  this.store[key] = value;
}
```
批量设置键值对。

**`mdelete(keys): Promise<void>`**
```typescript
for (const key of keys) {
  delete this.store[key];
}
```
批量删除键。

**`yieldKeys(prefix?): AsyncGenerator<string>`**
```typescript
async *yieldKeys(prefix?: string): AsyncGenerator<string> {
  const keys = Object.keys(this.store);
  for (const key of keys) {
    if (prefix === undefined || key.startsWith(prefix)) {
      yield key;
    }
  }
}
```
枚举所有键，可按前缀过滤。

---

## 使用示例

```typescript
import { InMemoryStore } from "@langchain/core/stores";
import { AIMessage, HumanMessage } from "@langchain/core/messages";

const store = new InMemoryStore<BaseMessage>();

// 批量写入
await store.mset([
  ["session:1:msg:0", new HumanMessage("Hello")],
  ["session:1:msg:1", new AIMessage("Hi there!")],
]);

// 批量读取
const messages = await store.mget(["session:1:msg:0", "session:1:msg:1"]);

// 按前缀枚举
const keys = [];
for await (const key of store.yieldKeys("session:1:")) {
  keys.push(key);
}

// 批量删除
await store.mdelete(keys);
```

---

## 与其他文件的关系

- **`load/serializable.ts`**：`BaseStore` 继承 `Serializable`。
- **`chat_history.ts`**（间接）：某些 ChatMessageHistory 实现将 `BaseStore` 作为底层存储后端。
- **外部存储集成**（如 Redis、Upstash）：实现 `BaseStore` 接口提供持久化存储。
