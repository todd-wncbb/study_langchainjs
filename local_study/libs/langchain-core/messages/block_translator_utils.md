# block_translators/utils.ts — 翻译器工具函数

## 概述

`block_translators/utils.ts` 提供了一组轻量级的类型守卫函数和工具函数，供所有 block translator 文件共用。这些函数封装了频繁使用的类型检查逻辑，减少重复代码并提升类型安全性。

---

## 核心函数

### `_isContentBlock<T>(block, type)`

最核心的类型守卫，同时检查对象合法性和 `type` 字段值：

```ts
export function _isContentBlock<T extends string>(
  block: unknown,
  type: T
): block is ContentBlock & { type: T } {
  return _isObject(block) && block.type === type;
}
```

在所有翻译器的条件判断中大量使用：

```ts
// 示例：检测 Anthropic thinking block
if (_isContentBlock(block, "thinking") && _isString(block.thinking)) {
  // 此处 block 的类型已收窄为 ContentBlock & { type: "thinking" }
}
```

---

### 基础类型守卫

```ts
export function _isObject(value: unknown): value is Record<string, unknown> {
  return typeof value === "object" && value !== null;
}

export function _isArray<T>(value: unknown): value is T[] {
  return Array.isArray(value);
}

export function _isString(value: unknown): value is string {
  return typeof value === "string";
}

export function _isNumber(value: unknown): value is number {
  return typeof value === "number";
}

export function _isBytesArray(value: unknown): value is Uint8Array {
  return value instanceof Uint8Array;
}
```

这些函数以 `_` 前缀标记为内部使用（虽然实际上是导出的），语义清晰且类型安全，避免了直接使用 `typeof` 判断时的重复。

---

### `safeParseJson<T>(value)`

```ts
export function safeParseJson<T = unknown>(value: string): T | undefined {
  try {
    return JSON.parse(value);
  } catch {
    return undefined;
  }
}
```

静默忽略 JSON 解析错误，返回 `undefined`。用于处理部分服务器工具输入（如 Anthropic `server_tool_use` 的 `partial_json` 字段）。

---

### `iife`

```ts
export const iife = <T>(fn: () => T): T => fn();
```

立即执行函数表达式的类型安全封装（与 `utils.ts` 中的定义相同，两处独立定义）。用于在 block translator 中编写内联的复杂逻辑同时获得返回值：

```ts
// 示例：提取 web_search 的查询词
const query = iife(() => {
  if (typeof block.input === "string") return block.input;
  if (_isObject(block.input) && _isString(block.input.query)) return block.input.query;
  if (_isString(block.partial_json)) {
    const json = safeParseJson<{ query?: string }>(block.partial_json);
    if (json?.query) return json.query;
  }
  return "";
});
```

---

## 设计理念

这些工具函数体现了 block translator 设计中的几个关键原则：

1. **防御性编程**：所有来自 provider API 的数据都视为不可信的 `unknown` 类型，通过这些守卫函数逐步收窄类型。

2. **零依赖**：`utils.ts` 不依赖任何 messages 内部模块（除 `ContentBlock` 类型），确保可在任何 translator 文件中安全引入。

3. **类型信息保留**：`_isContentBlock` 的泛型设计（`block is ContentBlock & { type: T }`）在类型收窄后保留了 `ContentBlock` 的索引签名，允许访问 provider 特有字段。

---

## 与其他文件的关系

`utils.ts` 被所有 block translator 文件导入：

| 使用文件 | 使用的函数 |
|---------|-----------|
| `block_translators/anthropic.ts` | `_isContentBlock`、`_isString`、`_isArray`、`_isNumber`、`_isObject`、`safeParseJson`、`iife` |
| `block_translators/openai.ts` | `_isContentBlock`、`_isObject`、`_isString`、`_isArray`、`iife` |
| `block_translators/data.ts` | `_isContentBlock`、`_isObject`、`_isString` |

注：`content/index.ts` 是唯一的依赖项，仅用于 `_isContentBlock` 的返回类型注解。
