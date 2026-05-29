# tools/index.ts 代码解释

## 概述

`index.ts` 是 tools 模块的主入口文件，定义了 LangChain 工具系统的核心类（`StructuredTool`, `Tool`, `DynamicTool`, `DynamicStructuredTool`）以及工具工厂函数 `tool()`。它实现了工具的完整生命周期：输入验证、回调触发、执行、输出格式化。

## 核心类分析

### `StructuredTool<SchemaT, ...>`

```typescript
export abstract class StructuredTool<
  SchemaT = ToolInputSchemaBase,
  SchemaOutputT = ToolInputSchemaOutputType<SchemaT>,
  SchemaInputT = ToolInputSchemaInputType<SchemaT>,
  ToolOutputT = ToolOutputType,
  ToolEventT = ToolEventType,
>
  extends BaseLangChain<StructuredToolCallInput<SchemaT, SchemaInputT>, ToolOutputT | ToolMessage>
  implements StructuredToolInterface<SchemaT, SchemaInputT, ToolOutputT>
```

**最重要的基类**：所有结构化工具的根类。

**抽象属性**（子类必须实现）：
- `name: string` — 工具名称（传递给 LLM）
- `description: string` — 工具描述（传递给 LLM）
- `schema: SchemaT` — 输入 schema（Zod 或 JSON Schema）

**可选配置**：
- `returnDirect: boolean` — 设为 `true` 时 Agent 收到此工具结果后会停止循环
- `responseFormat: ResponseFormat` — 输出格式（默认 `"content"`）
- `verboseParsingErrors: boolean` — 是否显示详细解析错误
- `defaultConfig: ToolRunnableConfig` — 默认运行配置
- `extras?: Record<string, unknown>` — 提供商特定额外字段

#### `_call` 抽象方法

```typescript
protected abstract _call(
  arg: SchemaOutputT,
  runManager?: CallbackManagerForToolRun,
  parentConfig?: ToolRunnableConfig
): Promise<ToolOutputT> | AsyncGenerator<ToolEventT, ToolOutputT>;
```

子类实现工具的核心逻辑。支持两种返回形式：
- `Promise<ToolOutputT>` — 普通异步工具
- `AsyncGenerator<ToolEventT, ToolOutputT>` — 流式工具（每次 yield 一个事件，最终 return 结果）

#### `invoke(input, config?)` 方法

```typescript
async invoke<TInput, TConfig>(input: TInput, config?: TConfig)
  : Promise<ToolReturnType<TInput, TConfig, ToolOutputT>>
```

推荐使用的调用方法（取代已弃用的 `call`）：
1. 若输入是 `ToolCall`，提取 `args` 并将完整 `ToolCall` 存入 `enrichedConfig.toolCall`
2. 委托给 `call` 方法

#### `call(arg, configArg?, tags?)` 方法（核心实现）

这是工具执行的完整生命周期实现：

```
1. 输入验证（Zod / JSON Schema）
        ↓
2. 配置回调管理器（CallbackManager.configure）
        ↓
3. 确定 toolCallId（从 arg 或 config 中提取）
        ↓
4. 触发 handleToolStart 回调
        ↓
5. 执行 _call（处理普通 Promise 和 AsyncGenerator）
        ↓
6. 处理流式事件（AsyncGenerator → consumeAsyncGenerator）
        ↓
7. 格式化输出（_formatToolOutput）
        ↓
8. 触发 handleToolEnd 回调
        ↓
9. 返回 ToolMessage 或原始输出
```

**输入验证逻辑**：

```typescript
if (isInteropZodSchema(this.schema)) {
  parsed = await interopParseAsync(this.schema as InteropZodType, inputForValidation);
} else {
  // JSON Schema 验证（使用 @cfworker/json-schema）
  const result = validate(inputForValidation, this.schema as ValidationSchema);
  if (!result.valid) throw new ToolInputParsingException(...);
}
```

**流式工具处理**：

```typescript
const raw = await this._call(parsed, runManager, config);
result = isAsyncGenerator(raw)
  ? await consumeAsyncGenerator(raw, async (chunk) => {
      try { await runManager?.handleToolEvent(chunk); } catch (streamError) { ... }
    })
  : raw;
```

若 `_call` 返回 `AsyncGenerator`，通过 `consumeAsyncGenerator` 逐步消耗，同时对每个 yield 的 chunk 触发 `handleToolEvent` 回调。

---

### `Tool<ToolOutputT, ToolEventT>`

```typescript
export abstract class Tool<ToolOutputT, ToolEventT> extends StructuredTool<
  StringInputToolSchema, ...
>
```

简化版工具，schema 固定为 `z.object({ input: z.string().optional() }).transform(obj => obj.input)`，即接受一个可选的字符串参数 `input`。

**重写 `call`**：将字符串/undefined 输入包装为 `{ input: arg }` 格式后委托给父类。

---

### `DynamicTool<ToolOutputT, ToolEventT>`

```typescript
export class DynamicTool<ToolOutputT, ToolEventT> extends Tool<ToolOutputT, ToolEventT>
```

通过函数动态创建的字符串输入工具。

**构造参数**：
```typescript
{
  name: string;
  description: string;
  func: (input: string, runManager?, config?) => Promise<ToolOutputT> | AsyncGenerator<...>;
}
```

**`_call` 实现**：直接调用传入的 `func`：
```typescript
_call(input: string, runManager?, parentConfig?): ... {
  return this.func(input, runManager, parentConfig);
}
```

---

### `DynamicStructuredTool<SchemaT, ...>`

```typescript
export class DynamicStructuredTool<SchemaT, ...> extends StructuredTool<SchemaT, ...>
```

通过函数动态创建的结构化输入工具，支持 Zod 和 JSON Schema。

**构造参数**：
```typescript
{
  name: string;
  description: string;
  schema: SchemaT;
  func: (input: SchemaOutputT, runManager?, config?) => Promise<ToolOutputT> | AsyncGenerator<...>;
}
```

---

### `BaseToolkit`

```typescript
export abstract class BaseToolkit {
  abstract tools: StructuredToolInterface[];

  getTools(): StructuredToolInterface[] {
    return this.tools;
  }
}
```

工具集（toolkit）的基类，将相关工具组合在一起。

## `tool()` 工厂函数

```typescript
export function tool<SchemaT, NameT, ...>(
  func: ...,
  fields: ToolWrapperParams<SchemaT, NameT>
): DynamicStructuredTool | DynamicTool
```

`tool()` 是创建工具的推荐方式，根据 schema 类型自动选择创建 `DynamicTool`（字符串 schema）还是 `DynamicStructuredTool`（对象 schema）。

**决策逻辑**：
```typescript
const isSimpleStringSchema = isSimpleStringZodSchema(fields.schema);
const isStringJSONSchema = validatesOnlyStrings(fields.schema);

if (!fields.schema || isSimpleStringSchema || isStringJSONSchema) {
  return new DynamicTool({ ... });
}
return new DynamicStructuredTool({ ... });
```

**函数包装**：`tool()` 在传入的 `func` 外面包裹了一层 Promise 和 `AsyncLocalStorage` 上下文：

```typescript
func: async (input, runManager, config) => {
  return new Promise<ToolOutputT>((resolve, reject) => {
    // 处理 abort signal
    if (config?.signal) {
      listener = () => { cleanup(); reject(getAbortSignalError(config.signal)); };
      config.signal.addEventListener("abort", listener, { once: true });
    }
    
    const childConfig = patchConfig(config, { callbacks: runManager?.getChild() });
    
    void AsyncLocalStorageProviderSingleton.runWithConfig(
      pickRunnableConfigKeys(childConfig),
      async () => {
        const result = await func(input, childConfig);
        // 处理 AsyncGenerator 结果
        if (isAsyncGenerator(result)) { resolve(result); return; }
        // 处理 abort
        if (config?.signal?.aborted) { cleanup(); return; }
        resolve(result);
      }
    );
  });
}
```

关键处理：
1. **AbortSignal 支持**：监听取消信号，取消时 reject Promise
2. **AsyncLocalStorage 上下文**：确保工具执行在正确的上下文中运行（用于自动回调传播）
3. **子配置传播**：通过 `runManager?.getChild()` 创建子回调管理器

## `_formatToolOutput` 内部函数

```typescript
function _formatToolOutput<TOutput>({ content, artifact, toolCallId, name, metadata }): ToolMessage | TOutput
```

根据 `toolCallId` 是否存在来决定输出格式：
- 有 `toolCallId`（来自 Agent 的工具调用）→ 包装为 `ToolMessage`
- 无 `toolCallId`（直接调用）→ 返回原始输出

`ToolMessage` 包含 `status: "success"`, `tool_call_id`, `name`, `metadata` 等字段，是 LLM 多轮对话中工具结果的标准表示。

## 使用示例

```typescript
import { tool } from "@langchain/core/tools";
import { z } from "zod";

// 结构化工具
const calculator = tool(
  async ({ a, b, operation }) => {
    if (operation === "add") return a + b;
    if (operation === "multiply") return a * b;
    throw new Error("Unknown operation");
  },
  {
    name: "calculator",
    description: "Perform basic math operations",
    schema: z.object({
      a: z.number().describe("First number"),
      b: z.number().describe("Second number"),
      operation: z.enum(["add", "multiply"]).describe("Operation to perform"),
    }),
  }
);

// 流式工具（使用 AsyncGenerator）
const streamingTool = tool(
  async function*({ query }) {
    yield "Searching...";
    yield "Processing results...";
    return `Found: ${query}`;
  },
  {
    name: "search",
    schema: z.object({ query: z.string() }),
    description: "Search for information",
  }
);
```

## 与其他文件的关系

- **继承自**：`../language_models/base.js` 中的 `BaseLangChain`
- **依赖**：
  - `types.ts` — 所有类型定义
  - `utils.ts` — `_isToolCall`, `_configHasToolCallId`, `ToolInputParsingException`
  - `../callbacks/manager.js` — 回调系统
  - `../messages/tool.js` — `ToolCall`, `ToolMessage`
  - `../singletons/index.js` — AsyncLocalStorage 单例
