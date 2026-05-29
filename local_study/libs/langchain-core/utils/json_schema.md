# json_schema.ts — JSON Schema 转换与验证工具

## 概述

`utils/json_schema.ts` 是 langchain-core 中处理 JSON Schema 的核心工具，负责将 Zod v3/v4 schema 或 Standard Schema 转换为 JSON Schema 格式（用于向 LLM 描述工具参数结构），并提供 JSON Schema 验证功能。

---

## 类型定义

### `ToJSONSchemaParams`

```typescript
export type ToJSONSchemaParams = NonNullable<Parameters<typeof toJSONSchema>[1]>;
```

Zod v4 `toJSONSchema` 函数第二个参数的类型，控制转换行为（如目标 draft 版本）。

### `JSONSchema` / `JsonSchema7Type`（重导出）

来自 `./zod-to-json-schema/index.js`，是整个 langchain 生态系统中 JSON Schema 类型的统一来源。后续计划逐步替换为更标准化的方式（如 Zod v4 原生），但目前通过此文件统一重导出以减少依赖耦合。

---

## 性能优化：WeakMap 缓存

```typescript
const _jsonSchemaCache = new WeakMap<object, JSONSchema>();
```

**设计动机**：在 Agent 场景中，工具的 schema 对象在每次 LLM 调用时都保持不变（同一个引用），但 `toJSONSchema` 转换是有成本的。通过 WeakMap 缓存，当同一个 schema 对象再次传入时可以直接返回缓存结果。

**为什么用 WeakMap**：WeakMap 不持有强引用，当 schema 对象被 GC 时缓存自动清理，不会造成内存泄漏。

**何时绕过缓存**：如果传入了 `params` 参数（自定义转换选项），则不使用缓存，因为相同的 schema 对象在不同 params 下可能产生不同结果。

---

## 核心函数：`toJsonSchema`

```typescript
export function toJsonSchema(
  schema: StandardJSONSchemaV1 | InteropZodType | JSONSchema,
  params?: ToJSONSchemaParams
): JSONSchema
```

统一的 schema 转换入口，支持三种输入类型：

| 输入类型 | 处理方式 |
|---------|---------|
| Standard JSON Schema V1（非 Zod v4） | 调用 `schema["~standard"].jsonSchema.input({ target: "draft-07" })` |
| Zod v4 schema | 提取输入类型 schema，对 Object schema 应用 strict 模式，调用 `toJSONSchema` |
| Zod v3 schema | 调用 `zodToJsonSchema(schema)` |
| 普通 JSON Schema 对象 | 直接返回 |

**Zod v4 的特殊处理**：
1. 先通过 `interopZodTransformInputSchema` 去除 transform 层，获取输入类型 schema（而非输出类型）。
2. 对 ZodObject 应用 `interopZodObjectStrict`，在 JSON Schema 中添加 `additionalProperties: false`，确保 LLM 不会生成额外字段。

---

## 函数：`validatesOnlyStrings(schema: unknown): boolean`

```typescript
export function validatesOnlyStrings(schema: unknown): boolean
```

检测一个 JSON Schema 是否**只验证字符串**。这用于区分 `DynamicTool`（字符串输入）和 `StructuredTool`（对象输入）。

**检测逻辑**：
- `{ type: "string" }` → `true`
- `{ enum: ["a", "b"] }` → `true`（仅字符串枚举值）
- `{ const: "hello" }` → `true`
- `allOf`：任意一个子 schema 只验证字符串 → `true`
- `anyOf` / `oneOf`：所有子 schema 都只验证字符串 → `true`
- `not`：返回 `false`（太复杂，不判断）
- `$ref`：尝试解引用后递归检测

---

## 重导出的类型

```typescript
export {
  type JsonSchema7Type,
  type JsonSchema7Type as JSONSchema,
  type JsonSchema7ArrayType,
  type JsonSchema7ObjectType,
  type JsonSchema7StringType,
  type JsonSchema7NumberType,
  type JsonSchema7NullableType,
} from "./zod-to-json-schema/index.js";

export { deepCompareStrict, Validator } from "@cfworker/json-schema";
```

- `JSONSchema` 系列类型：用于类型检查 JSON Schema 对象。
- `deepCompareStrict`：深度严格比较两个 JSON Schema 是否等价。
- `Validator`：来自 `@cfworker/json-schema`，用于验证数据是否符合 JSON Schema（也用于 `validatesOnlyStrings` 中的 `$ref` 解引用）。

---

## 设计思路

### 统一 Schema 入口的必要性

langchain-core 需要同时支持 Zod v3（大量现有代码）和 Zod v4（新版 API），以及 Standard Schema 规范（面向未来）。通过 `toJsonSchema` 这个统一入口，调用方无需关心底层 schema 类型，框架自动选择正确的转换路径。

### Strict 模式的意义

向 LLM 传递工具定义时，使用 `additionalProperties: false` 的严格模式可以防止 LLM 幻觉出额外字段，提升工具调用的可靠性。

---

## 与其他文件的关系

- **`utils/types/zod.ts`**：提供 Zod v3/v4 检测函数（`isZodSchemaV3`、`isZodSchemaV4`）和操作函数。
- **`utils/standard_schema.ts`**：提供 `isStandardJsonSchema` 类型守卫。
- **`utils/function_calling.ts`**：`convertToOpenAIFunction` 等函数调用 `toJsonSchema` 生成工具参数 schema。
- **`tools/types.ts`**（间接）：工具定义使用此模块进行 schema 转换。
