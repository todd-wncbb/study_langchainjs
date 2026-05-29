# content/tools.ts — 工具相关内容块

## 概述

`content/tools.ts` 通过 `Tools` 命名空间定义了所有与工具调用相关的内容块类型。这些类型代表工具调用在 `content` 数组中的内容块形式（区别于 `tool.ts` 中的接口形式——后者用于 `AIMessage.tool_calls` 字段）。

---

## `KNOWN_BLOCK_TYPES` 常量

```ts
export const KNOWN_BLOCK_TYPES = [
  "tool_call",
  "tool_call_chunk",
  "invalid_tool_call",
  "server_tool_call",
  "server_tool_call_chunk",
  "server_tool_call_result",
];
```

---

## `Tools` 命名空间

### `Tools.ToolCall<TName, TArgs>`

```ts
export interface ToolCall<TName extends string = string, TArgs = unknown>
  extends BaseContentBlock {
  readonly type: "tool_call";
  name: TName;    // 工具名称
  args: TArgs;    // 工具参数（已解析的对象）
}
```

在 `v1` 格式的 `content` 数组中代表一次完整的工具调用。这与 `tool.ts` 中的 `ToolCall` 接口语义相同，但以 content block 的形式存在。

---

### `Tools.ToolCallChunk<TName>`

```ts
export interface ToolCallChunk<TName extends string = string>
  extends BaseContentBlock {
  readonly type: "tool_call_chunk";
  name?: TName;    // 工具名称片段（可能为 undefined）
  args?: string;   // JSON 参数片段（字符串形式）
  index?: string | number;  // 流式块的位置索引
}
```

流式场景下的工具调用片段，需要通过 `collapseToolCallChunks` 拼接为完整的 `ToolCall`。

---

### `Tools.InvalidToolCall<TName>`

```ts
export interface InvalidToolCall<TName extends string = string>
  extends BaseContentBlock {
  readonly type: "invalid_tool_call";
  name?: TName;
  args?: string;     // 未能解析的原始 JSON 字符串
  error?: string;    // 错误描述
  index?: string | number;
}
```

代表解析失败的工具调用，保留原始数据以供调试。

---

### `Tools.ServerToolCall<TName, TArgs>`

```ts
export interface ServerToolCall<TName extends string = string, TArgs = unknown>
  extends BaseContentBlock {
  readonly type: "server_tool_call";
  name: TName;
  args: TArgs;
}
```

**服务器端工具**的调用块，代表由 provider 服务端直接处理的工具（如 Anthropic 的 `web_search`、OpenAI 的 `code_interpreter`），区别于用户自定义工具。

---

### `Tools.ServerToolCallChunk<TName>`

```ts
export interface ServerToolCallChunk<TName extends string = string>
  extends BaseContentBlock {
  readonly type: "server_tool_call_chunk";
  name?: TName;
  args?: string;
}
```

服务器端工具调用的流式片段。

---

### `Tools.ServerToolCallResult<TOutput>`

```ts
export interface ServerToolCallResult<TOutput = Record<string, unknown>>
  extends BaseContentBlock {
  readonly type: "server_tool_call_result";
  toolCallId: string;              // 对应的 ServerToolCall.id
  status: "success" | "error";
  output: TOutput;                 // 工具执行结果
}
```

服务器端工具的执行结果，由 provider 返回并嵌入 AI 消息的 content 中。

---

### `Tools.Standard`

```ts
export type Standard =
  | ToolCall
  | ToolCallChunk
  | InvalidToolCall
  | ServerToolCall
  | ServerToolCallChunk
  | ServerToolCallResult;
```

所有工具相关块的联合类型。

---

## 用户工具 vs 服务器工具

| 特征 | 用户工具（`ToolCall`）| 服务器工具（`ServerToolCall`）|
|------|---------------------|------------------------------|
| 定义方 | 用户/开发者在 LangChain 中定义 | Provider（Anthropic/OpenAI）内置 |
| 执行方 | 用户代码执行 | Provider 服务端执行 |
| 结果传递 | 通过 `ToolMessage` 回传 | 直接出现在 AI 消息 content 中 |
| 示例 | 自定义计算器、数据库查询 | `web_search`、`code_interpreter` |

---

## `tool.ts` 接口 vs `content/tools.ts` 接口的区别

`tool.ts` 中的 `ToolCall`、`ToolCallChunk`、`InvalidToolCall` 与 `content/tools.ts` 中的同名接口在语义上完全一致，区别在于：

- `tool.ts` 版本：用于 `AIMessage.tool_calls`、`AIMessageChunk.tool_call_chunks` 等**消息字段**。
- `content/tools.ts` 版本：实现 `BaseContentBlock`，用于 `content` **数组内的块**（v1 格式）。

两者在 `AIMessage` 构造函数中会进行双向同步。

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|---------|------|
| `content/base.ts` | `BaseContentBlock` 基础接口 |

`Tools.Standard` 是 `ContentBlock.Standard`（`content/index.ts`）的组成部分之一。
Block translators（`anthropic.ts`、`openai.ts`）将 provider 格式的工具使用块转换为 `Tools.ToolCall`、`Tools.ServerToolCall` 等标准格式。
