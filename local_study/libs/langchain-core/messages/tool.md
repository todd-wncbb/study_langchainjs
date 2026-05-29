# tool.ts — 工具消息与工具调用类型

## 概述

`tool.ts` 承担双重职责：
1. 定义 `ToolMessage` 与 `ToolMessageChunk`（工具执行结果消息）。
2. 定义 `ToolCall`、`ToolCallChunk`、`InvalidToolCall` 接口及 `defaultToolCallParser` 工具函数。

工具调用是现代 LLM 应用的核心功能。`AIMessage.tool_calls` 携带模型的调用意图，执行完毕后将结果封装为 `ToolMessage` 回传给模型。

---

## 工具调用相关接口

### `ToolCall<TName, TArgs>`

```ts
export interface ToolCall<
  TName extends string = string,
  TArgs extends Record<string, any> = Record<string, any>,
> {
  readonly type?: "tool_call";
  id?: string;      // 工具调用的唯一标识符
  name: TName;      // 工具名称
  args: TArgs;      // 已解析为对象的参数
}
```

`ToolCall` 是模型请求调用工具的结构化表示，`args` 已从 JSON 字符串解析为对象。

---

### `ToolCallChunk<TName>`

```ts
export interface ToolCallChunk<TName extends string = string> {
  readonly type?: "tool_call_chunk";
  id?: string;      // 工具调用 ID 的片段
  name?: TName;     // 工具名称（可能在后续块中）
  args?: string;    // JSON 参数的片段（字符串形式）
  index?: number;   // 用于识别同一工具调用的各个块
}
```

在流式场景下，单次工具调用可能跨越多个 chunk。`index` 相同的 chunks 属于同一次工具调用，需要拼接 `args` 后才能解析为完整参数。

**合并示例**：

```ts
const leftChunks = [{ name: "foo", args: '{"a":', index: 0 }];
const rightChunks = [{ name: undefined, args: '1}', index: 0 }];

// 合并后：[{ name: "foo", args: '{"a":1}', index: 0 }]
// 经 collapseToolCallChunks 解析后：
// tool_calls: [{ name: "foo", args: { a: 1 }, id: ..., type: "tool_call" }]
```

---

### `InvalidToolCall<TName>`

```ts
export interface InvalidToolCall<TName extends string = string> {
  readonly type?: "invalid_tool_call";
  id?: string;
  name?: TName;
  args?: string;    // 未能解析的原始 JSON 字符串
  error?: string;   // 错误描述
  index?: string | number;
}
```

当工具调用的 JSON 参数解析失败时，将生成 `InvalidToolCall` 而非抛出异常，保证流水线的健壮性。

---

### `defaultToolCallParser(rawToolCalls)`

```ts
export function defaultToolCallParser(
  rawToolCalls: Record<string, any>[]
): [ToolCall[], InvalidToolCall[]] {
  for (const toolCall of rawToolCalls) {
    if (!toolCall.function) continue;
    const functionName = toolCall.function.name;
    try {
      const functionArgs = JSON.parse(toolCall.function.arguments);
      toolCalls.push({ name: functionName || "", args: functionArgs || {}, id: toolCall.id });
    } catch {
      invalidToolCalls.push({
        name: functionName,
        args: toolCall.function.arguments,
        id: toolCall.id,
        error: "Malformed args.",
      });
    }
  }
  return [toolCalls, invalidToolCalls];
}
```

用于将 `additional_kwargs.tool_calls`（OpenAI 旧格式：`{ function: { name, arguments } }`）转换为新的 `ToolCall[]` 格式。

---

## 核心类分析

### `ToolMessage<TStructure>`

```ts
export class ToolMessage<TStructure extends MessageStructure = MessageStructure>
  extends BaseMessage<TStructure, "tool">
  implements DirectToolOutput
{
  readonly type = "tool" as const;
  lc_direct_tool_output = true as const;  // 标记可直接作为工具输出
  tool_call_id: string;    // 对应 AIMessage.tool_calls 中某次调用的 ID
  status?: "success" | "error";  // 工具执行状态
  artifact?: any;          // 工具的完整输出（可能比 content 更详细）
  metadata?: Record<string, unknown>;
}
```

#### `tool_call_id` 的作用

`tool_call_id` 建立了 `ToolMessage` 与 `AIMessage.tool_calls` 之间的关联。模型根据此 ID 匹配对应的工具结果：

```ts
// AIMessage 包含工具调用意图
const aiMsg = new AIMessage({
  content: "",
  tool_calls: [{ id: "call_001", name: "search", args: { query: "LangChain" } }],
});

// ToolMessage 携带工具执行结果
const toolMsg = new ToolMessage({
  content: "搜索结果：...",
  tool_call_id: "call_001",  // 与 call_001 对应
});
```

#### `artifact` 字段

`artifact` 用于存储不应直接发送给模型但需要在其他代码中使用的完整工具输出。例如：模型只需要摘要，但后续处理需要原始数据。

#### 构造函数重载

```ts
// 形式1：分离参数
new ToolMessage("工具结果", "call_001", "search_tool");

// 形式2：完整字段对象
new ToolMessage({
  content: "工具结果",
  tool_call_id: "call_001",
  status: "success",
});
```

---

### `DirectToolOutput` 接口

```ts
export interface DirectToolOutput {
  readonly lc_direct_tool_output: true;
}
```

`ToolMessage` 实现此接口，使自定义工具 (`BaseTool`) 可以直接返回 `ToolMessage` 实例，绕过自动字符串转换逻辑。

---

### `ToolMessageChunk<TStructure>`

流式工具消息块，`concat` 时合并 `artifact`（使用 `_mergeObj`）和 `status`（使用 `_mergeStatus`）：

```ts
concat(chunk: ToolMessageChunk<TStructure>) {
  const Cls = this.constructor as Constructor<this>;
  return new Cls({
    content: mergeContent(this.content, chunk.content),
    additional_kwargs: _mergeDicts(this.additional_kwargs, chunk.additional_kwargs),
    response_metadata: _mergeDicts(this.response_metadata, chunk.response_metadata),
    artifact: _mergeObj(this.artifact, chunk.artifact),
    tool_call_id: this.tool_call_id,   // 保持不变，不合并
    id: this.id ?? chunk.id,
    status: _mergeStatus(this.status, chunk.status),  // 任一 error 则结果为 error
  });
}
```

---

## 已废弃的类型守卫

```ts
/** @deprecated 使用 ToolMessage.isInstance(x) 代替 */
export function isToolMessage(x: unknown): x is ToolMessage { ... }

/** @deprecated 使用 ToolMessageChunk.isInstance(x) 代替 */
export function isToolMessageChunk(x: BaseMessageChunk): x is ToolMessageChunk { ... }
```

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|----------|------|
| `base.ts` | `BaseMessage`、`BaseMessageChunk`、`mergeContent`、`_mergeDicts`、`_mergeObj`、`_mergeStatus` |
| `message.ts` | `$InferMessageContent`、`MessageStructure` |
| `utils.ts` | `Constructor` 类型辅助 |

`ToolCall`、`ToolCallChunk`、`InvalidToolCall` 接口被以下文件导入：
- `ai.ts`：`AIMessage.tool_calls`、`AIMessageChunk.tool_call_chunks` 的类型
- `utils.ts`：`collapseToolCallChunks`、`coerceMessageLikeToMessage` 中的工具调用处理
- `content/tools.ts`：`ContentBlock.Tools` 命名空间中定义了相同语义的 content block 版本
