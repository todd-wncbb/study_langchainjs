# block_translators/openai.ts — OpenAI 内容块翻译器

## 概述

`block_translators/openai.ts` 负责将 OpenAI API 格式的 AI 消息内容块转换为 LangChain 标准化的 v1 `ContentBlock.Standard` 格式。该翻译器需处理两种截然不同的 OpenAI API 格式：

1. **Chat Completions API**：传统的 `{ type: "text" }` / `{ type: "image_url", image_url: {...} }` 格式。
2. **Responses API**：较新的格式，包含推理摘要（reasoning summary）、工具输出（tool_outputs）、代码解释器等特性。

导出 `ChatOpenAITranslator`，注册为 `"openai"` provider 的翻译器。

---

## 两种 OpenAI API 格式

### Chat Completions 格式

```ts
// 输入
{ type: "text", text: "Hello" }
{ type: "image_url", image_url: { url: "https://..." } }
{ type: "image_url", image_url: { url: "data:image/png;base64,..." } }
{ type: "input_audio", input_audio: { data: "...", format: "mp3" } }
```

### Responses API 格式

```ts
// 输入（additional_kwargs.reasoning）
{ summary: [{ type: "summary_text", text: "推理文本" }] }

// 输入（additional_kwargs.tool_outputs）
{ type: "web_search_call", id: "ws_001", action: { query: "..." } }
{ type: "code_interpreter_call", code: "print('hello')", outputs: [...] }
{ type: "file_search_call", queries: [...], results: [...] }
{ type: "mcp_call", id: "mcp_001", input: {...} }
{ type: "image_generation_call", result: "base64data...", id: "img_001" }
```

---

## 核心函数详解

### `convertToV1FromChatCompletions(message)`

处理 Chat Completions API 格式（完整消息）：

```ts
export function convertToV1FromChatCompletions(message: AIMessage): Array<ContentBlock.Standard>
```

**转换流程**：
1. 字符串内容 → `{ type: "text", text: "..." }`（非空时）
2. 数组内容 → 调用 `convertToV1FromChatCompletionsInput`
3. 追加 `tool_calls` → `{ type: "tool_call", ... }`

### `convertToV1FromChatCompletionsInput(blocks)`

逐块处理 Chat Completions 格式的内容数组：

```ts
export function convertToV1FromChatCompletionsInput(
  blocks: Array<ContentBlock>
): Array<ContentBlock.Standard>
```

通过 `isOpenAIDataBlock`（定义于 `data.ts`）识别 OpenAI 特有块，调用 `convertToV1FromOpenAIDataBlock` 转换。

**转换映射**：

| 输入格式 | 输出格式 |
|---------|---------|
| `{ type: "image_url", image_url: { url: "https://..." } }` | `{ type: "image", url: "https://..." }` |
| `{ type: "image_url", image_url: { url: "data:image/png;base64,..." } }` | `{ type: "image", mimeType: "image/png", data: "..." }` |
| `{ type: "input_audio", input_audio: { data: "...", format: "mp3" } }` | `{ type: "audio", data: "...", mimeType: "audio/mp3" }` |
| `{ type: "file", file: { data: "...", file_id: "..." } }` | `{ type: "file", fileId: "..." }` |
| 其他 | 原样通过 |

### `convertToV1FromResponses(message)`

处理 Responses API 格式（完整消息）：

```ts
export function convertToV1FromResponses(message: AIMessage): Array<ContentBlock.Standard>
```

**输出顺序**（生成器函数，按以下顺序 yield）：

1. **推理摘要**（若存在 `additional_kwargs.reasoning.summary`）：
   ```
   → { type: "reasoning", reasoning: "推理文本..." }
   ```

2. **消息内容**（text blocks，含 annotations 处理）：
   ```
   { type: "text", text: "...", annotations: [{ type: "url_citation", ... }] }
   →
   { type: "text", text: "...", annotations: [{ type: "citation", url: "...", ... }] }
   ```

3. **工具调用**（`tool_calls` 字段）：
   ```
   → { type: "tool_call", id, name, args }
   ```

4. **工具输出**（`additional_kwargs.tool_outputs`）：

   | 输入类型 | 输出 |
   |---------|------|
   | `web_search_call` | `server_tool_call` (name: "web_search") + 可选 `server_tool_call_result` |
   | `file_search_call` | `server_tool_call` (name: "file_search") + 可选 `server_tool_call_result` |
   | `code_interpreter_call` | `server_tool_call` (name: "code_interpreter") + `server_tool_call_result` |
   | `mcp_call` | `server_tool_call` (name: "mcp_call") |
   | `mcp_list_tools` | `server_tool_call` (name: "mcp_list_tools") |
   | `image_generation_call` | `{ type: "image", mimeType: "image/png", data: ... }` + `non_standard` |
   | `computer_call` / `mcp_approval_request` | `non_standard` |

---

### `convertToV1FromResponsesChunk(message)`

处理 Responses API 流式块，在 `convertToV1FromResponses` 基础上追加 `tool_call_chunks`：

```ts
for (const toolCallChunk of message.tool_call_chunks ?? []) {
  yield {
    type: "tool_call_chunk",
    id: toolCallChunk.id,
    name: toolCallChunk.name,
    args: toolCallChunk.args,
  };
}
```

---

### `convertResponsesAnnotation(annotation)`

处理 Responses API 中的文本注解（引用）：

```
url_citation → { type: "citation", url, title, startIndex, endIndex }
file_citation → { type: "citation", title: filename, startIndex: index, endIndex: index, fileId }
其他 → 原样返回
```

---

### `ChatOpenAITranslator`

```ts
export const ChatOpenAITranslator: StandardContentBlockTranslator = {
  translateContent: (message) => {
    if (typeof message.content === "string") {
      return convertToV1FromChatCompletions(message);
    }
    return convertToV1FromResponses(message);    // 数组内容 → Responses API 路径
  },
  translateContentChunk: (message) => {
    if (typeof message.content === "string") {
      return convertToV1FromChatCompletionsChunk(message);
    }
    return convertToV1FromResponsesChunk(message);
  },
};
```

注意：通过 `content` 字段是否为字符串来自动判断 API 格式（Chat Completions 通常返回字符串，Responses API 通常返回数组）。

---

## 翻译器调用链

```
AIMessage.contentBlocks
  └── response_metadata.model_provider === "openai"
        └── getTranslator("openai")
              └── ChatOpenAITranslator.translateContent(message)
                    ├── string content → convertToV1FromChatCompletions
                    │     ├── text block → ContentBlock.Text
                    │     ├── image_url → ContentBlock.Multimodal.Image
                    │     └── tool_calls → ContentBlock.Tools.ToolCall
                    └── array content → convertToV1FromResponses
                          ├── reasoning.summary → ContentBlock.Reasoning
                          ├── text blocks → ContentBlock.Text（含 Citation）
                          ├── tool_calls → ContentBlock.Tools.ToolCall
                          └── tool_outputs → ContentBlock.Tools.ServerToolCall/Result
```

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|---------|------|
| `block_translators/index.ts` | `StandardContentBlockTranslator` 接口；全局注册表 |
| `block_translators/utils.ts` | `_isContentBlock`、`_isObject`、`_isString`、`_isArray`、`iife` |
| `block_translators/data.ts` | `convertToV1FromOpenAIDataBlock`、`isOpenAIDataBlock` |
| `content/index.ts` | `ContentBlock` 类型 |
| `ai.ts` | `AIMessage`、`AIMessageChunk`（输入消息类型）|
