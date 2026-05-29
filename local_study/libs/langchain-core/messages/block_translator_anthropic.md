# block_translators/anthropic.ts — Anthropic 内容块翻译器

## 概述

`block_translators/anthropic.ts` 负责将 Anthropic API 格式的 AI 消息内容块转换为 LangChain 标准化的 v1 `ContentBlock.Standard` 格式。这是跨 provider 内容统一化机制的核心实现之一。

该翻译器导出 `ChatAnthropicTranslator`，注册在全局翻译器注册表中（key: `"anthropic"`），当 `AIMessage.response_metadata.model_provider === "anthropic"` 时自动调用。

---

## 翻译架构

Anthropic 使用与 LangChain 标准格式不同的内容块结构。该翻译器处理以下映射：

| Anthropic 格式 | LangChain 标准格式 |
|----------------|-------------------|
| `{ type: "text", text: "..." }` | `{ type: "text", text: "..." }` |
| `{ type: "text", text: "...", citations: [...] }` | `{ type: "text", text: "...", annotations: [...] }` |
| `{ type: "thinking", thinking: "..." }` | `{ type: "reasoning", reasoning: "..." }` |
| `{ type: "redacted_thinking", ... }` | `{ type: "non_standard", value: block }` |
| `{ type: "tool_use", id, name, input }` | `{ type: "tool_call", id, name, args: input }` |
| `{ type: "input_json_delta", ... }` | `{ type: "tool_call_chunk", id, name, args, index }` |
| `{ type: "server_tool_use", name: "web_search", ... }` | `{ type: "server_tool_call", name: "web_search", args: { query } }` |
| `{ type: "server_tool_use", name: "code_execution", ... }` | `{ type: "server_tool_call", name: "code_execution", args: { code } }` |
| `{ type: "web_search_tool_result", ... }` | `{ type: "server_tool_call_result", name: "web_search", ... }` |
| `{ type: "code_execution_tool_result", ... }` | `{ type: "server_tool_call_result", name: "code_execution", ... }` |
| `{ type: "mcp_tool_use", ... }` | `{ type: "server_tool_call", name: "mcp_tool_use", ... }` |
| `{ type: "mcp_tool_result", ... }` | `{ type: "server_tool_call_result", name: "mcp_tool_use", ... }` |
| `{ type: "container_upload", ... }` | `{ type: "server_tool_call", name: "container_upload", ... }` |
| Anthropic document/image block | `{ type: "file"/"image", ... }` |
| 未知类型 | `{ type: "non_standard", value: block }` |

---

## 核心函数详解

### `convertToV1FromAnthropicContentBlock(block)`

处理 Anthropic 的多媒体内容块（document 和 image），将其 `source` 对象转为 `Multimodal.Data` 的三种标准数据记录形式：

```ts
export function convertToV1FromAnthropicContentBlock(
  block: ContentBlock
): ContentBlock.Standard | undefined
```

**支持的源类型映射**：

```
Anthropic document block:
  source.type === "base64" → { type: "file", mimeType: ..., data: ... }
  source.type === "url"    → { type: "file", url: ... }
  source.type === "file"   → { type: "file", fileId: ... }
  source.type === "text"   → { type: "file", mimeType: "text/plain", data: ... }

Anthropic image block:
  source.type === "base64" → { type: "image", mimeType: ..., data: ... }
  source.type === "url"    → { type: "image", url: ... }
  source.type === "file"   → { type: "image", fileId: ... }
```

---

### `convertToV1FromAnthropicInput(content)`

批量转换内容数组（无消息上下文版本），用于 `BaseMessage.contentBlocks` getter 的管道：

```ts
export function convertToV1FromAnthropicInput(
  content: Array<ContentBlock>
): Array<ContentBlock.Standard>
```

遍历每个块，调用 `convertToV1FromAnthropicContentBlock`，若无法转换则原样通过（`block as ContentBlock.Standard`）。

---

### `convertToV1FromAnthropicMessage(message)`（主要入口）

完整的消息级翻译，有消息上下文（可访问 `tool_call_chunks`）：

```ts
export function convertToV1FromAnthropicMessage(
  message: AIMessage
): Array<ContentBlock.Standard>
```

使用生成器函数逐块处理，关键转换逻辑：

**思维链（Extended Thinking）**：

```ts
// Anthropic ThinkingBlock
{ type: "thinking", thinking: "...", signature: "..." }
→
{ type: "reasoning", reasoning: "...", signature: "..." }
```

**工具调用**：

```ts
// Anthropic ToolUseBlock
{ type: "tool_use", id: "123", name: "calculator", input: { a: 1 } }
→
{ type: "tool_call", id: "123", name: "calculator", args: { a: 1 } }
```

**引用注解**（Citations）：

Anthropic 的引用格式（`char_location`、`page_location`、`content_block_location`、`web_search_result_location`、`search_result_location`）通过 `convertAnthropicAnnotation` 统一转换为 `ContentBlock.Citation` 格式：

```ts
// char_location
{ type: "char_location", document_title: "...", start_char_index: 0, end_char_index: 100, cited_text: "..." }
→
{ type: "citation", source: "char", title: "...", startIndex: 0, endIndex: 100, citedText: "..." }
```

**服务器工具（web_search）**：

```ts
// Anthropic ServerToolUseBlock (web_search)
{ type: "server_tool_use", name: "web_search", id: "ws_001", input: { query: "..." } }
→
{ id: "ws_001", type: "server_tool_call", name: "web_search", args: { query: "..." } }
```

---

### `ChatAnthropicTranslator`

```ts
export const ChatAnthropicTranslator: StandardContentBlockTranslator = {
  translateContent: convertToV1FromAnthropicMessage,
  translateContentChunk: convertToV1FromAnthropicMessage,
};
```

注册为 `"anthropic"` provider 的翻译器。`translateContent` 和 `translateContentChunk` 使用同一函数（因为 Anthropic 的完整消息和消息块共享大部分逻辑）。

---

## 翻译器调用链

```
AIMessage.contentBlocks
  └── response_metadata.model_provider === "anthropic"
        └── getTranslator("anthropic")
              └── ChatAnthropicTranslator.translateContent(message)
                    └── convertToV1FromAnthropicMessage(message)
                          ├── TextBlock → ContentBlock.Text（含 annotations）
                          ├── ThinkingBlock → ContentBlock.Reasoning
                          ├── ToolUseBlock → ContentBlock.Tools.ToolCall
                          ├── ServerToolUseBlock → ContentBlock.Tools.ServerToolCall
                          ├── document/image block → ContentBlock.Multimodal.File/Image
                          └── 未知块 → ContentBlock.NonStandard
```

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|---------|------|
| `block_translators/index.ts` | `StandardContentBlockTranslator` 接口；全局注册表 |
| `block_translators/utils.ts` | `_isContentBlock`、`_isString`、`_isArray`、`_isNumber`、`_isObject`、`safeParseJson`、`iife` |
| `content/index.ts` | `ContentBlock` 类型及其子命名空间 |
| `ai.ts` | `AIMessage`、`AIMessageChunk`（输入消息类型）|
| `base.ts` | `BaseMessage`（用于 `_isAIMessageChunk` 检测）|
