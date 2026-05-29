# hash.ts — 哈希工具

## 概述

`utils/hash.ts` 是一个轻量的哈希工具模块，提供 SHA-256 哈希函数和哈希键编码器类型。

---

## 导出内容

### `sha256`（重导出）

```typescript
export { sha256 } from "./js-sha256/hash.js";
```

SHA-256 哈希函数，用于将字符串生成确定性的哈希值。内联了 `js-sha256` 库（避免外部依赖版本冲突）。

### `HashKeyEncoder` 类型

```typescript
export type HashKeyEncoder = (...strings: string[]) => string;
```

哈希键编码器的函数类型。接受多个字符串（如 prompt 内容、LLM 标识符），返回一个用于缓存查找的 key 字符串。

---

## 主要用途

哈希主要用于 LLM 响应缓存（`BaseCache`）：

```typescript
// caches/index.ts
export const defaultHashKeyEncoder: HashKeyEncoder = (...strings) =>
  sha256(strings.join("_"));
```

缓存键由 `sha256(prompt + "_" + llmKey)` 生成，确保：
- 相同的 prompt + LLM 配置 → 相同的缓存键
- 不同的 prompt 或 LLM → 不同的缓存键（极低概率碰撞）
- 缓存键长度固定（64个十六进制字符），适合作为 Map key

---

## 设计思路

使用内联库（`./js-sha256/`）而非直接依赖 npm 包，是为了：
1. 避免 `js-sha256` 版本不一致导致的兼容问题
2. 在 Edge Runtime（Cloudflare Workers 等）中无需依赖 Node.js `crypto` 模块

---

## 与其他文件的关系

- **`caches/index.ts`**：`defaultHashKeyEncoder` 基于此模块的 `sha256`。
- **`BaseCache`**（间接）：所有 LLM 缓存实现通过哈希生成 lookup key。
