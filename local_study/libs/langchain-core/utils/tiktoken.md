# tiktoken.ts — Token 计数工具（tiktoken 集成）

## 概述

`utils/tiktoken.ts` 提供基于 OpenAI tiktoken 的 token 计数功能，用于估算文本长度（token 数量），常用于提示词长度控制和上下文窗口管理。

---

## 实现原理

tiktoken 的编码表（如 `cl100k_base.json`）体积较大，不适合打包进应用。该模块通过网络按需加载：

```typescript
const cache: Record<string, Promise<Tiktoken>> = {};
const caller = new AsyncCaller({});
```

模块级缓存 `cache` 存储各编码方式的 Tiktoken 实例 Promise（键为编码名称），避免重复加载。`caller` 是模块级 `AsyncCaller` 实例，提供并发控制和重试能力。

---

## 函数：`getEncoding(encoding: TiktokenEncoding)`

```typescript
export async function getEncoding(encoding: TiktokenEncoding)
```

按编码名称获取 Tiktoken 实例。

**工作流程**：
1. 检查 `cache` 中是否已有该编码的 Promise。
2. 如没有，通过 `caller.fetch` 从 CDN（`https://tiktoken.pages.dev/js/${encoding}.json`）下载编码表。
3. 解析 JSON 并创建 `Tiktoken` 实例，存入缓存。
4. 如果加载失败，从缓存删除该键（下次可以重试）。

**编码表来源**：`tiktoken.pages.dev` 是 tiktoken 官方托管的 CDN，提供各种编码表的 JSON 文件。

---

## 函数：`encodingForModel(model: TiktokenModel)`

```typescript
export async function encodingForModel(model: TiktokenModel)
```

根据模型名称自动选择对应的编码方式：

```typescript
return getEncoding(getEncodingNameForModel(model));
```

`getEncodingNameForModel` 来自 `js-tiktoken/lite`，维护了模型名称到编码名称的映射（如 `gpt-4` → `cl100k_base`）。

---

## 常用编码方式

| 编码名称 | 适用模型 |
|---------|---------|
| `cl100k_base` | GPT-4, GPT-3.5-turbo, text-embedding-ada-002 |
| `p50k_base` | text-davinci-002/003 |
| `r50k_base` | GPT-3 系列 |
| `o200k_base` | GPT-4o 系列 |

---

## 设计思路

### 懒加载 + 缓存

编码表文件较大（约 500KB-2MB），按需加载可避免应用启动时不必要的开销。Promise 缓存确保同一编码方式只加载一次，并发请求也只发起一次网络请求（多个调用者共享同一个 Promise）。

### 使用 AsyncCaller 的原因

通过 `AsyncCaller.fetch` 发起网络请求，可以获得自动重试能力（网络抖动时自动重试），提升可靠性。

---

## 与其他文件的关系

- **`utils/async_caller.ts`**：提供带重试的 `fetch` 封装。
- **`language_models/base.ts`**（间接）：LLM 基类可能使用 tiktoken 估算 token 数量以检测上下文溢出。
