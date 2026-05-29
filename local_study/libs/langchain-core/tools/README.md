# tools 模块总览

## 模块职责

`tools` 模块定义了 LangChain 中"工具"（Tool）的核心抽象。工具是 LLM Agent 可以调用的外部功能单元，包含名称、描述、输入 Schema 和执行函数。工具系统负责：

1. **定义工具契约**：名称、描述、输入 Schema（用于向 LLM 描述工具）
2. **输入验证**：使用 Zod 或 JSON Schema 验证 LLM 传来的参数
3. **执行管理**：触发回调、处理流式输出、管理生命周期
4. **输出格式化**：将工具返回值包装为标准的 `ToolMessage` 或直接返回

## 文件结构

```
tools/
├── index.ts   # 核心类和工厂函数（StructuredTool, Tool, DynamicTool, tool()）
├── types.ts   # TypeScript 类型系统（接口、类型别名、类型守卫）
└── utils.ts   # 辅助函数（_isToolCall, ToolInputParsingException）
```

## 核心类层次

```
BaseLangChain
└── StructuredTool<SchemaT>          # 抽象基类，任意结构化输入
    ├── Tool                          # 简化版，只接受字符串输入
    │   └── DynamicTool               # 函数创建的字符串输入工具
    └── DynamicStructuredTool<SchemaT> # 函数创建的结构化输入工具
```

## 工具创建方式

### 方式一：`tool()` 工厂函数（推荐）

```typescript
import { tool } from "@langchain/core/tools";
import { z } from "zod";

const myTool = tool(
  async ({ name }) => `Hello, ${name}!`,
  {
    name: "greet",
    description: "Greet someone by name",
    schema: z.object({
      name: z.string().describe("Name of the person to greet"),
    }),
  }
);
```

工厂函数自动根据 schema 类型选择创建 `DynamicTool` 或 `DynamicStructuredTool`。

### 方式二：继承 `StructuredTool`

```typescript
import { StructuredTool } from "@langchain/core/tools";
import { z } from "zod";

class SearchTool extends StructuredTool {
  name = "search";
  description = "Search the web";
  schema = z.object({ query: z.string() });

  async _call({ query }) {
    return await searchAPI(query);
  }
}
```

适合需要状态、复杂初始化或可复用的工具。

### 方式三：继承 `Tool`（字符串输入）

```typescript
class EchoTool extends Tool {
  name = "echo";
  description = "Echo the input";

  async _call(input: string) {
    return input;
  }
}
```

## 工具调用生命周期

```
invoke(input) / call(input, config)
    │
    ├── _isToolCall(input) ? 提取 args 和 toolCallId
    │
    ├── 输入验证
    │   ├── Zod schema → interopParseAsync
    │   └── JSON Schema → @cfworker/json-schema validate
    │
    ├── CallbackManager.configure（合并 callbacks）
    │
    ├── handleToolStart（触发所有 handlers）
    │
    ├── _call(validatedInput, runManager, config)
    │   ├── 普通 Promise → await
    │   └── AsyncGenerator → consumeAsyncGenerator
    │       └── 每个 chunk → handleToolEvent
    │
    ├── _formatToolOutput
    │   ├── toolCallId 存在 → new ToolMessage(...)
    │   └── 否则 → 返回原始结果
    │
    └── handleToolEnd（触发所有 handlers）
```

## 流式工具（Streaming Tools）

工具的 `_call` 方法可以返回 `AsyncGenerator`，实现流式输出：

```typescript
const streamingTool = tool(
  async function*({ query }) {
    yield { type: "status", message: "Searching..." };
    await delay(1000);
    yield { type: "progress", percent: 50 };
    return { type: "result", data: await search(query) };
  },
  { name: "search", schema: z.object({ query: z.string() }), ... }
);
```

每次 `yield` 的值会触发 `handleToolEvent` 回调，最终的 `return` 值作为工具结果。

## Schema 支持

| Schema 类型 | 验证库 | 使用场景 |
|------------|--------|---------|
| Zod v3/v4 | `zod` | 强类型，transform 支持 |
| JSON Schema | `@cfworker/json-schema` | 无 Zod 依赖，LLM 生成的 schema |

## 关键类型关系

```
StructuredToolCallInput<SchemaT> = SchemaInputT | ToolCall | (string if schema outputs string)
      ↓ invoke / call
ToolReturnType<TInput, TConfig, TOutput> = ToolMessage (if toolCallId) | TOutput
```

## 与 LangGraph 的集成

`ToolRuntime` 类型（定义于 `types.ts`）支持 LangGraph 的运行时注入：

```typescript
const myTool = tool(
  async ({ name }, runtime: ToolRuntime) => {
    const state = runtime.state;          // 访问图状态
    const toolCallId = runtime.toolCallId; // 当前工具调用 ID
    await runtime.store?.mset([["key", "val"]]);  // 持久存储
    runtime.writer?.("Streaming update"); // 流式输出
    return `Hello ${name}`;
  },
  { name: "greet", schema: z.object({ name: z.string() }), ... }
);
```

## 与其他模块的关系

- **上游**：`language_models/base.js` — 继承 `BaseLangChain`
- **下游**：`agents/` — Agent 使用工具列表
- **集成**：`callbacks/manager.js` — 回调管理
- **消息**：`messages/tool.js` — `ToolCall`, `ToolMessage` 类型
- **类型**：`utils/types/zod.js` — Zod 跨版本适配
