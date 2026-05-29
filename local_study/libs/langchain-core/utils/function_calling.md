# function_calling.ts — 工具到 OpenAI 函数调用格式转换

## 概述

`utils/function_calling.ts` 提供将 LangChain 工具（`StructuredTool`、`RunnableToolLike`）转换为 OpenAI Function Calling / Tool Calling 格式的工具函数。

---

## 重导出（向后兼容）

```typescript
export {
  isStructuredTool,
  isStructuredToolParams,
  isRunnableToolLike,
  isLangChainTool,
} from "../tools/types.js";
```

这些类型守卫函数已移至 `tools/types.ts`，此处重导出保持向后兼容。

---

## 函数：`convertToOpenAIFunction`

```typescript
export function convertToOpenAIFunction(
  tool: StructuredToolInterface | RunnableToolLike | StructuredToolParams,
  fields?: { strict?: boolean } | number
): FunctionDefinition
```

将 LangChain 工具转换为 OpenAI `functions` 参数格式（旧 API）。

**返回结构**：
```typescript
{
  name: tool.name,
  description: tool.description,
  parameters: toJsonSchema(tool.schema),  // Zod schema → JSON Schema
  strict?: boolean,  // 仅在 fields.strict 显式设置时包含
}
```

**参数说明**：
- `fields.strict`：启用后，OpenAI 保证模型输出严格匹配函数定义的 JSON Schema。
- `fields` 为 `number` 类型时被忽略（`@TODO 0.3.0 Remove the number typing` 注释，历史遗留兼容）。

---

## 函数：`convertToOpenAITool`

```typescript
export function convertToOpenAITool(
  tool: StructuredToolInterface | Record<string, any> | RunnableToolLike,
  fields?: { strict?: boolean } | number
): ToolDefinition
```

将 LangChain 工具转换为 OpenAI `tools` 参数格式（新 API）。

**返回结构**：
```typescript
{
  type: "function",
  function: {
    name: ...,
    description: ...,
    parameters: ...,
    strict?: ...
  }
}
```

**逻辑**：
1. 如果 `tool` 是 LangChain 工具（`isLangChainTool` 返回 `true`），调用 `convertToOpenAIFunction` 并包装。
2. 否则，视 `tool` 为已经是 `ToolDefinition` 格式，直接使用。
3. 如果设置了 `strict`，写入 `toolDef.function.strict`。

---

## 设计思路

### schema 转换的统一入口

两个函数都通过 `toJsonSchema(tool.schema)` 进行 schema 转换（来自 `utils/json_schema.ts`），自动处理 Zod v3、Zod v4 和 Standard Schema 的差异，调用方无需关心 schema 版本。

### 为什么保留 `number` 类型？

这是一个历史遗留问题。早期版本中，第二个参数表示索引而非配置对象，为保持向后兼容暂时保留，计划在 0.3.0 版本移除。

---

## 与其他文件的关系

- **`utils/json_schema.ts`**：`toJsonSchema` 是核心依赖，处理 schema 转换。
- **`language_models/base.ts`**：`FunctionDefinition`、`ToolDefinition` 类型定义在此处。
- **`tools/types.ts`**：`StructuredToolInterface`、`isLangChainTool` 等定义来源。
- **`runnables/base.ts`**：`RunnableToolLike` 类型定义来源。
- **各 LLM 实现**（如 `@langchain/openai`）：调用这些函数将工具绑定到模型。
