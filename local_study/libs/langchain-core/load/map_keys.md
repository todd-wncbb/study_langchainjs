# load/map_keys.ts — 键名转换工具

## 概述

`load/map_keys.ts` 提供了 JSON 序列化/反序列化时的键名转换工具，主要处理 JavaScript 的 camelCase 命名惯例与 JSON（以及 Python）的 snake_case 惯例之间的互转。

---

## 类型定义

### `SerializedFields`

```typescript
export interface SerializedFields {
  [key: string]: any;
}
```

序列化字段的通用类型，键为字符串，值为任意类型。

### `SerializedKeyAlias`

```typescript
export interface SerializedKeyAlias {
  [key: string]: string;
}
```

键名别名映射表，用于手动覆盖自动转换结果。

---

## 内部转换函数

### `snakeCase(key: string): string`

```typescript
function snakeCase(key: string): string {
  return key
    .replace(UPPER_TO_WORD_BOUNDARY, "$1_$2")    // XMLParser → XML_Parser
    .replace(LOWER_TO_UPPER_BOUNDARY, "$1_$2")   // camelCase → camel_Case
    .replace(SEPARATORS, "_")                     // 统一分隔符
    .toLowerCase();
}
```

将 camelCase/PascalCase 转换为 snake_case：
- `openAIApiKey` → `open_ai_api_key`
- `maxTokens` → `max_tokens`

### `camelCase(key: string): string`

```typescript
function camelCase(key: string): string {
  const trimmed = key.trim();
  if (!/[-_\s]/.test(trimmed)) return trimmed;
  return trimmed
    .replace(SEPARATORS, "_")
    .toLowerCase()
    .replace(/_+([a-z0-9])/g, (_, char: string) => char.toUpperCase());
}
```

将 snake_case 转换为 camelCase：
- `open_ai_api_key` → `openAiApiKey`
- `max_tokens` → `maxTokens`

---

## 公共函数

### `keyToJson(key, map?): string`

```typescript
export function keyToJson(key: string, map?: SerializedKeyAlias): string {
  return map?.[key] || snakeCase(key);
}
```

序列化时使用：优先查找 aliases 映射（`lc_aliases`），没有则自动转换为 snake_case。

### `keyFromJson(key, map?): string`

```typescript
export function keyFromJson(key: string, map?: SerializedKeyAlias): string {
  return map?.[key] || camelCase(key);
}
```

反序列化时使用：优先查找反转后的 aliases 映射，没有则自动转换为 camelCase。

### `mapKeys(fields, mapper, map?): SerializedFields`

```typescript
export function mapKeys(
  fields: SerializedFields,
  mapper: typeof keyToJson,
  map?: SerializedKeyAlias
): SerializedFields
```

对 `fields` 对象的所有键应用 `mapper` 转换。

**示例**（序列化方向）：
```typescript
mapKeys(
  { openAIApiKey: "sk-...", maxTokens: 100 },
  keyToJson,
  { openAIApiKey: "openai_api_key" }
)
// 结果：{ openai_api_key: "sk-...", max_tokens: 100 }
```

**示例**（反序列化方向）：
```typescript
mapKeys(
  { openai_api_key: "sk-...", max_tokens: 100 },
  keyFromJson,
  { openai_api_key: "openAIApiKey" }
)
// 结果：{ openAIApiKey: "sk-...", maxTokens: 100 }
```

---

## 设计思路

LangChain.js 中属性名遵循 JavaScript 的 camelCase 惯例，但：
1. LangChain Python 使用 snake_case
2. 序列化 JSON 为了可读性和跨语言兼容，也使用 snake_case
3. `lc_aliases` 允许手动指定特殊情况（如 `openAIApiKey` → `openai_api_key` 而不是 `open_a_i_api_key`）

自动转换减少了手动维护 aliases 的工作量，手动 aliases 覆盖处理特殊案例。

---

## 与其他文件的关系

- **`load/serializable.ts`**：`toJSON` 使用 `keyToJson` 和 `mapKeys` 转换 kwargs 键名。
- **`load/index.ts`**：`reviver` 使用 `keyFromJson` 和 `mapKeys` 将 JSON 键转回构造参数名。
