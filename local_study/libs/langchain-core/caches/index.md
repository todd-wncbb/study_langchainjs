# caches/index.ts — LLM 响应缓存

## 概述

`caches/index.ts` 定义了 LangChain 的 LLM 响应缓存体系。缓存可以避免对相同输入重复调用 LLM，节省 API 费用并提高响应速度。

---

## 辅助函数

### `defaultHashKeyEncoder`

```typescript
export const defaultHashKeyEncoder: HashKeyEncoder = (...strings) =>
  sha256(strings.join("_"));
```

默认的缓存键生成函数：将 prompt 和 LLM key 用 `_` 连接后计算 SHA-256 哈希。

### `deserializeStoredGeneration(storedGeneration)`

从存储格式反序列化为 `Generation` 对象：
- 如果有 `message` 字段，通过 `mapStoredMessageToChatMessage` 将存储的消息还原为 `BaseMessage`
- 否则只还原 `text` 字段

### `serializeGeneration(generation)`

将 `Generation` 对象序列化为可存储格式（`StoredGeneration`）：
- 对于 `ChatGeneration`，调用 `message.toDict()` 序列化消息

---

## 抽象基类：`BaseCache<T>`

```typescript
export abstract class BaseCache<T = Generation[]> {
  protected keyEncoder: HashKeyEncoder = defaultHashKeyEncoder;

  makeDefaultKeyEncoder(keyEncoderFn: HashKeyEncoder): void {
    this.keyEncoder = keyEncoderFn;
  }

  abstract lookup(prompt: string, llmKey: string): Promise<T | null>;
  abstract update(prompt: string, llmKey: string, value: T): Promise<void>;
}
```

所有缓存实现的基类，泛型 `T` 默认为 `Generation[]`（可以是 `ChatGeneration[]` 或其他类型）。

**`makeDefaultKeyEncoder`**：允许替换默认的哈希键生成策略（例如使用更快的哈希算法，或添加前缀以支持多租户）。

---

## `InMemoryCache<T>` 类

```typescript
export class InMemoryCache<T = Generation[]> extends BaseCache<T> {
  private cache: Map<string, T>;

  constructor(map?: Map<string, T>) {
    super();
    this.cache = map ?? new Map();
  }
  ...
}
```

内存缓存实现，使用 `Map` 存储，键为 SHA-256 哈希。

### 方法

**`lookup(prompt, llmKey): Promise<T | null>`**

```typescript
return Promise.resolve(
  this.cache.get(this.keyEncoder(prompt, llmKey)) ?? null
);
```

**`update(prompt, llmKey, value): Promise<void>`**

```typescript
this.cache.set(this.keyEncoder(prompt, llmKey), value);
```

**`static global(): InMemoryCache`**

```typescript
static global(): InMemoryCache {
  return new InMemoryCache(GLOBAL_MAP);
}
```

返回使用全局共享 Map 的缓存实例。多个 `InMemoryCache.global()` 调用共享同一份数据。

---

## 全局 Map

```typescript
const GLOBAL_MAP = new Map();
```

模块级别的全局缓存 Map，供 `InMemoryCache.global()` 使用。

---

## 设计思路

### 为什么 `T` 默认是 `Generation[]` 而不是 `Generation`？

一次 LLM 调用可以返回多个候选答案（通过 `n` 参数）。缓存存储的是整个候选列表，与 `LLMResult.generations` 的结构一致。

### 为什么 `lookup` 返回 `Promise<T | null>` 而不是直接返回 `T`？

方便实现外部缓存（Redis、数据库等）——这些实现需要异步 IO。内存实现虽然不需要异步，但统一接口使替换更容易。

---

## 与其他文件的关系

- **`utils/hash.ts`**：提供 `sha256` 函数和 `HashKeyEncoder` 类型。
- **`outputs.ts`**：`Generation`、`ChatGeneration` 类型定义在此处。
- **`language_models/base.ts`**（间接）：LLM 基类在调用前检查缓存，调用后更新缓存。
