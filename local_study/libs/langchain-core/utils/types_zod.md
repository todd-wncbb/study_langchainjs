# utils/types/zod.ts — Zod v3/v4 兼容层

## 概述

`utils/types/zod.ts` 是 langchain-core 中最复杂的工具模块之一，提供了 Zod v3 和 Zod v4 之间的完整兼容层。由于 Zod 的两个主版本存在重大 API 差异，且下游包可能同时依赖两个版本，此文件通过定义轻量接口替代真实 Zod 类型，解决了 TypeScript 类型检查性能问题，并提供了统一的操作函数。

---

## 核心设计问题：为什么不直接使用 Zod 类型？

Zod 真实类型（`ZodType`）是 3400+ 行深度递归泛型，在大型 monorepo 中如果不同包加载了不同版本的 Zod，TypeScript 会进行完整的结构比较，导致：
- 语言服务器无响应
- `tsc` OOM
- "Type instantiation is excessively deep" 错误

**解决方案**：用最小化接口替代真实 Zod 类型，只保留 langchain-core 运行时实际使用的属性。

---

## 轻量接口定义

### `ZodV3Like<Output, Input>`

```typescript
export interface ZodV3Like<Output = any, Input = Output> {
  readonly _type: Output;
  readonly _output: Output;
  readonly _input: Input;
  readonly _def: ZodV3TypeDef;
  parse(data: unknown, params?: any): Output;
  safeParse(data: unknown, params?: any): { success: boolean; ... };
  parseAsync(data: unknown, params?: any): Promise<Output>;
  safeParseAsync(data: unknown, params?: any): Promise<...>;
  optional?(): ZodV3Like<Output | undefined, Input | undefined>;
  "~standard"?: any;
}
```

Zod v3 schema 的最小接口。通过 `_def.typeName` 字段（如 `"ZodObject"`）识别具体类型。

### `ZodV4Like<Output, Input>`

```typescript
export interface ZodV4Like<Output = any, Input = Output> {
  _zod: ZodV4Internals<Output, Input>;
  "~standard"?: any;
}
```

Zod v4 schema 的最小接口。通过 `_zod.def.type` 字段（如 `"object"`）识别具体类型。

### 联合类型

```typescript
export type InteropZodType<Output = any, Input = Output> =
  | ZodV3Like<Output, Input>
  | ZodV4Like<Output, Input>;
```

`InteropZodType` 是整个兼容层的核心类型，所有接受 schema 参数的地方都使用它。

---

## 版本检测函数

### `isZodSchemaV4(schema): boolean`

```typescript
export function isZodSchemaV4(schema: unknown): schema is ZodV4Like<...>
```

通过检测 `_zod.def` 属性判断是否为 Zod v4 schema。

### `isZodSchemaV3(schema): boolean`

```typescript
export function isZodSchemaV3(schema: unknown): schema is ZodV3Like<...>
```

通过检测 `_def.typeName`（且没有 `_zod` 属性）判断是否为 Zod v3 schema。

### 形态检测

| 函数 | 检测内容 |
|------|---------|
| `isZodObjectV3(obj)` | Zod v3 对象：`_def.typeName === "ZodObject"` |
| `isZodObjectV4(obj)` | Zod v4 对象：`_zod.def.type === "object"` |
| `isZodArrayV4(obj)` | Zod v4 数组：`_zod.def.type === "array"` |
| `isZodOptionalV4(obj)` | Zod v4 可选：`_zod.def.type === "optional"` |
| `isZodNullableV4(obj)` | Zod v4 可空：`_zod.def.type === "nullable"` |
| `isInteropZodObject(obj)` | v3 或 v4 对象 |
| `isInteropZodLiteral(obj)` | v3 或 v4 字面量 |
| `isSimpleStringZodSchema(schema)` | 基本字符串 schema（区分 DynamicTool） |
| `isShapelessZodSchema(schema)` | 无固定字段的 schema（String、Record 等） |

---

## 解析函数

### 同步/异步 safe parse

```typescript
export function interopSafeParse<T>(schema, input): InteropZodSafeParseResult<T>
export async function interopSafeParseAsync<T>(schema, input): Promise<...>
```

统一接口，内部分发到 v3 的 `safeParse` / `safeParseAsync` 或 v4 的 `parse` + try-catch。

### 严格 parse

```typescript
export function interopParse<T>(schema, input): T
export async function interopParseAsync<T>(schema, input): Promise<T>
```

解析失败时直接抛出。

---

## 对象操作函数

| 函数 | 作用 |
|------|------|
| `getInteropZodObjectShape(schema)` | 获取对象字段（v3: `.shape`，v4: `._zod.def.shape`） |
| `extendInteropZodObject(schema, ext)` | 扩展对象字段（v3: `.extend()`，v4: `util.extend()`） |
| `interopZodObjectPartial(schema)` | 全部字段可选（v3: `.partial()`，v4: `util.partial()`） |
| `interopZodObjectStrict(schema, recursive?)` | 禁止额外字段（v3: `.strict()`，v4: 修改 catchall 为 `never`） |
| `interopZodObjectPassthrough(schema, recursive?)` | 允许额外字段（v3: `.passthrough()`，v4: 修改 catchall 为 `unknown`） |
| `interopZodObjectMakeFieldsOptional(schema, predicate)` | 按条件使部分字段可选 |

---

## 特殊功能：Transform 输入类型提取

```typescript
export function interopZodTransformInputSchema(
  schema: InteropZodType,
  recursive = false
): InteropZodType
```

对于带 `transform` 的 schema（如 `z.string().transform(Number)`），提取输入类型（`string`）而非输出类型（`number`）。这在生成 JSON Schema 时至关重要：应描述 LLM 需要输出的格式（输入类型），而不是 transform 后的格式。

---

## 类型推断工具

```typescript
export type InferInteropZodInput<T>  = ...  // 推断输入类型
export type InferInteropZodOutput<T> = ...  // 推断输出类型
export type Mutable<T> = { -readonly [P in keyof T]: T[P] };  // 去除 readonly
```

---

## 与其他文件的关系

- **`utils/json_schema.ts`**：使用此文件的检测函数和操作函数进行 schema 转换。
- **`tools/types.ts`**：工具 schema 类型使用 `InteropZodType`。
- **`language_models/structured_output.ts`**（间接）：`withStructuredOutput` 使用这些函数处理输出 schema。
