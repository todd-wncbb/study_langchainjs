# tools/types.ts 代码解释

## 概述

`types.ts` 是 tools 模块的类型系统核心，定义了工具调用所需的所有 TypeScript 接口、类型别名和辅助函数。它不包含任何运行时逻辑，纯粹作为类型定义文件使用。

## 核心类型分析

### 基础类型

```typescript
export type ResponseFormat = "content" | "content_and_artifact" | string;
export type ToolOutputType = any;     // 工具返回值类型（宽泛）
export type ToolEventType = unknown;  // 流式工具的 yield 类型
```

`ResponseFormat` 控制工具输出的解释方式：
- `"content"`: 输出作为 `ToolMessage` 的内容
- `"content_and_artifact"`: 输出是 `[content, artifact]` 二元组，分别作为消息内容和附件

### `ToolReturnType<TInput, TConfig, TOutput>` 条件类型

```typescript
export type ToolReturnType<TInput, TConfig, TOutput> =
  TOutput extends DirectToolOutput
    ? TOutput  // 直接输出类型，不包装
    : TConfig extends { toolCall: { id: string } }
      ? ToolMessage  // config 含有 toolCall.id → 返回 ToolMessage
      : TConfig extends { toolCall: { id: undefined } }
        ? TOutput    // config 含有 toolCall 但 id 未定义 → 返回原始类型
        : TConfig extends { toolCall: { id?: string } }
          ? TOutput | ToolMessage  // 不确定 → 联合类型
          : TInput extends ToolCall
            ? ToolMessage  // 输入是 ToolCall → 返回 ToolMessage
            : TOutput;     // 否则返回原始类型
```

这个精密的条件类型确保了 TypeScript 能够在编译时正确推断工具调用的返回类型：
- 当输入或配置携带工具调用 ID 时，返回类型变为 `ToolMessage`
- 否则返回工具本身定义的 `ToolOutputT`

### Schema 相关类型

**`ToolInputSchemaBase`**
```typescript
export type ToolInputSchemaBase = InteropZodType | JSONSchema;
```
工具输入 schema 的基础类型：可以是 Zod schema（v3 或 v4），也可以是原生 JSON Schema。

**`ToolInputSchemaOutputType<T>`** 和 **`ToolInputSchemaInputType<T>`**
```typescript
export type ToolInputSchemaOutputType<T> = T extends InteropZodType
  ? InferInteropZodOutput<T>
  : T extends JSONSchema
    ? unknown
    : never;
```

这两个工具类型负责从 schema 推断 TypeScript 类型：
- **OutputType**: 经过 Zod transform 后的类型（如 `.transform()` 会改变输出类型）
- **InputType**: 传入 Zod 前的原始类型

当使用 JSON Schema 时，类型为 `unknown`（JSON Schema 不携带 TypeScript 类型信息）。

**`StructuredToolCallInput<SchemaT, SchemaInputT>`**
```typescript
export type StructuredToolCallInput<SchemaT, SchemaInputT> =
  | (ToolInputSchemaOutputType<SchemaT> extends string ? string : never)
  | SchemaInputT
  | ToolCall;
```

工具调用输入的联合类型：
1. 若 schema 输出是字符串，则允许直接传字符串
2. Schema 的输入类型（未经 transform 的结构）
3. `ToolCall` 对象（来自 LLM 的工具调用）

### 函数类型推断

**`InferToolEventFromFunc<F>`**
```typescript
export type InferToolEventFromFunc<F> = F extends (
  ...args: any[]
) => AsyncGenerator<infer Y, any, any>
  ? Y
  : ToolEventType;
```

从函数签名推断：若函数返回 `AsyncGenerator<Y, R>`，则 `Y` 是 yield 的事件类型。

**`InferToolOutputFromFunc<F>`**
```typescript
export type InferToolOutputFromFunc<F> = F extends (
  ...args: any[]
) => AsyncGenerator<any, infer R, any>
  ? R                          // AsyncGenerator 的返回类型
  : F extends (...args: any[]) => Promise<infer R>
    ? R                        // Promise 的解析类型
    : F extends (...args: any[]) => infer R
      ? R                      // 同步函数返回类型
      : ToolOutputType;        // 兜底
```

从函数类型自动推断输出类型，支持异步生成器、Promise 和同步函数三种形式。

## 核心接口

### `ToolParams`

```typescript
export interface ToolParams extends BaseLangChainParams {
  responseFormat?: ResponseFormat;  // 输出格式
  defaultConfig?: ToolRunnableConfig;  // 默认运行配置
  verboseParsingErrors?: boolean;  // 是否显示详细解析错误
  metadata?: Record<string, unknown>;  // 元数据
  extras?: Record<string, unknown>;  // 提供商特定额外字段
}
```

工具类构造参数的基础接口。

### `ToolRunnableConfig<ConfigurableFieldType, ContextSchema>`

```typescript
export type ToolRunnableConfig<...> = RunnableConfig<ConfigurableFieldType> & {
  toolCall?: ToolCall;    // 当前工具调用信息
  context?: ContextSchema;  // LangGraph 运行时上下文
};
```

扩展 `RunnableConfig`，增加工具调用特定字段。

### `StructuredToolParams`

```typescript
export interface StructuredToolParams extends Pick<
  StructuredToolInterface, "name" | "schema" | "extras"
> {
  description?: string;
}
```

最小化的工具参数接口，只包含向 LLM 描述工具所需的字段（`name`, `schema`, `extras`, `description`）。

### `StructuredToolInterface<SchemaT, SchemaInputT, ToolOutputT>`

完整的结构化工具接口，定义了工具必须实现的：
- `schema: SchemaT` — 输入 schema
- `name: string` — 工具名称
- `description: string` — 工具描述
- `returnDirect: boolean` — 是否直接返回（不继续 Agent 循环）
- `invoke(arg, configArg?)` — 调用工具（推荐使用）
- `call(arg, configArg?, tags?)` — 旧版调用方法（已弃用）
- `extras?: Record<string, unknown>` — 提供商特定字段

### `ToolRuntime<TState, TContext>`

```typescript
export type ToolRuntime<TState, TContext> = RunnableConfig & {
  state: TState extends InteropZodObject ? InferInteropZodOutput<TState> : ...;
  toolCallId: string;
  toolCall?: ToolCall;
  config: ToolRunnableConfig;
  context: TContext extends InteropZodObject ? InferInteropZodOutput<TContext> : ...;
  store: BaseStore<string, unknown> | null;
  writer: ((chunk: unknown) => void) | null;
};
```

LangGraph 集成的运行时上下文类型，在工具函数以 `(input, runtime: ToolRuntime)` 签名调用时自动注入。提供对图状态、存储、流式写入器等的访问。

## 类型守卫函数

### `isStructuredTool(tool?)`
检查是否是 `StructuredToolInterface` 实例（通过检查 `lc_namespace` 数组）。

### `isRunnableToolLike(tool?)`
检查是否是 `RunnableToolLike` 实例（通过检查 `lc_name() === "RunnableToolLike"`）。

### `isStructuredToolParams(tool?)`
检查对象是否满足 `StructuredToolParams` 的最小要求（有 `name` 和合法的 `schema`）。

### `isLangChainTool(tool?)`
最宽泛的检查，是以上三种情况的并集：
```typescript
export function isLangChainTool(tool?): tool is StructuredToolParams {
  return isStructuredToolParams(tool) || isRunnableToolLike(tool) || isStructuredTool(tool);
}
```

## 设计思路

### 条件类型的必要性

`ToolReturnType` 的复杂条件类型解决了一个真实的类型安全问题：工具可能返回原始类型或 `ToolMessage`，这取决于调用时的上下文。TypeScript 条件类型允许在编译时精确推断，而不是使用宽泛的联合类型。

### Input 与 Output 类型分离

Zod schema 的 `transform` 特性会改变类型：输入类型（`z.input`）与输出类型（`z.output`）可能不同。`ToolInputSchemaInputType` 和 `ToolInputSchemaOutputType` 的分离确保了：
- LLM 生成的参数（匹配 InputType）能够正确传递到工具
- 工具处理函数收到的是经过 transform 后的 OutputType

## 与其他文件的关系

- **被导入**：`index.ts` 中大量类型和函数均从此文件导入或重新导出
- **依赖**：
  - `../runnables/base.js` — `Runnable`, `RunnableInterface`, `RunnableToolLike`
  - `../messages/tool.js` — `ToolCall`, `ToolMessage`, `DirectToolOutput`
  - `../utils/types/zod.js` — Zod 相关工具类型
  - `../utils/json_schema.js` — `JSONSchema` 类型
  - `../stores.js` — `BaseStore`（供 `ToolRuntime` 使用）
