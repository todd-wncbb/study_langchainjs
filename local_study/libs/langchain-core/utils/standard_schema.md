# standard_schema.ts — Standard Schema 规范支持

## 概述

`utils/standard_schema.ts` 实现了对 [Standard Schema 规范](https://github.com/standard-schema/standard-schema)（`@standard-schema/spec`）的支持。Standard Schema 是一个跨验证库的统一接口规范，旨在让 Zod、Valibot、ArkType 等不同验证库的 schema 能在统一的 API 下使用。

---

## 类型定义

### `SerializableSchema<Input, Output>`

```typescript
export type SerializableSchema<Input = any, Output = Input> =
  StandardSchemaV1<Input, Output> & StandardJSONSchemaV1<Input, Output>;
```

同时满足两个标准的 schema 类型：
- **`StandardSchemaV1`**：支持 `~standard.validate` 接口（运行时数据验证）
- **`StandardJSONSchemaV1`**：支持 `~standard.jsonSchema` 接口（可生成 JSON Schema 用于向 LLM 描述）

`withStructuredOutput` 等需要工具定义的方法要求 schema 满足此组合类型。

---

## 类型守卫函数

### `isStandardSchema(schema): boolean`

```typescript
export function isStandardSchema<Input = any, Output = Input>(
  schema: unknown
): schema is StandardSchemaV1<Input, Output>
```

检测 schema 是否实现了 Standard Schema V1 的**验证接口**（`~standard.validate`）。

判断条件：
1. 是对象或函数
2. 有 `~standard` 属性
3. `~standard` 是对象
4. `~standard.validate` 存在

---

### `isStandardJsonSchema(schema): boolean`

```typescript
export function isStandardJsonSchema<Input = any, Output = Input>(
  schema: unknown
): schema is StandardJSONSchemaV1<Input, Output>
```

检测 schema 是否实现了 Standard Schema V1 的 **JSON Schema 生成接口**（`~standard.jsonSchema`）。

---

### `isSerializableSchema(schema): boolean`

```typescript
export function isSerializableSchema<Input = any, Output = Input>(
  schema: unknown
): schema is SerializableSchema<Input, Output>
```

检测 schema 是否同时满足验证和 JSON Schema 生成两个接口，即是否可用于 `withStructuredOutput`。

---

## Standard Schema 规范简介

Standard Schema 使用 `~standard` 命名空间（波浪号前缀表示协议属性，避免与用户属性冲突）：

```typescript
interface StandardSchemaV1 {
  readonly "~standard": {
    readonly version: 1;
    readonly vendor: string;
    validate: (value: unknown) => StandardSchemaV1.Result | Promise<StandardSchemaV1.Result>;
  };
}

interface StandardJSONSchemaV1 {
  readonly "~standard": {
    readonly jsonSchema?: StandardJSONSchemaV1.JSONSchemaFunction;
  };
}
```

符合 Standard Schema 的库（如 Zod v4）会在其 schema 对象上实现这个接口。

---

## 设计思路

### 为什么支持 Standard Schema？

LangChain.js 最初只支持 Zod，但随着 Valibot、ArkType 等验证库的流行，硬绑定 Zod 会限制用户选择。Standard Schema 提供了一个厂商中立的接口，使 LangChain 可以支持任何符合规范的验证库，同时不需要为每个库写特殊适配代码。

---

## 与其他文件的关系

- **`utils/json_schema.ts`**：`toJsonSchema` 函数使用 `isStandardJsonSchema` 检测并调用 `~standard.jsonSchema.input()`。
- **`utils/types/zod.ts`**：Zod 特定实现，与此文件的通用接口互补。
- **`tools/types.ts`**（间接）：工具 schema 的类型定义引用 `SerializableSchema`。
