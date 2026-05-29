# language_models 模块总览

## 模块职责

`language_models` 模块定义了 LangChain 中所有语言模型的**抽象层**：基类、接口、类型，以及流式输出协议。具体模型（如 `ChatOpenAI`、`ChatAnthropic`）在各自的 integration 包中实现这些抽象。

---

## 架构图

```
Runnable (runnables/base.ts)
  └── BaseLangChain (base.ts)
        └── BaseLanguageModel (base.ts)
              ├── BaseLLM (llms.ts)          ← 传统文本补全模型
              │     └── LLM (llms.ts)        ← 简化版，只需实现 _call
              └── BaseChatModel (chat_models.ts) ← 对话模型
                    └── SimpleChatModel      ← 简化版，只需实现 _call
```

---

## 文件职责

| 文件 | 职责 |
|------|------|
| `base.ts` | `BaseLanguageModel` 基类；`getModelContextSize` 等工具函数；`TokenUsage`、`StructuredOutputMethodOptions` 等核心类型 |
| `chat_models.ts` | `BaseChatModel`：对话模型基类，处理缓存、流式、结构化输出、回调生命周期 |
| `llms.ts` | `BaseLLM`/`LLM`：传统文本补全模型基类 |
| `event.ts` | **新流式协议**：`ChatModelStreamEvent` 联合类型及各种事件接口（纯类型） |
| `stream.ts` | `ChatModelStream` 及子流类（`TextContentStream` 等）；`ReplayBuffer` 实现多消费者 |
| `compat.ts` | 旧 `ChatGenerationChunk` → 新 `ChatModelStreamEvent` 适配器 |
| `structured_output.ts` | `withStructuredOutput` 的 parser 选择和 pipeline 组装工具函数 |
| `profile.ts` | `ModelProfile` 接口：声明模型能力（多模态、tool calling 等） |
| `utils.ts` | `iife`、`castStandardMessageContent` 内部工具 |

---

## 新旧流式协议

```
旧协议（Legacy）:
  _streamResponseChunks → AsyncGenerator<ChatGenerationChunk>

新协议（v2）:
  _streamChatModelEvents → AsyncGenerator<ChatModelStreamEvent>
  
适配层:
  convertChunksToEvents (compat.ts)
  旧协议 ──→ 新协议事件流
  
消费层:
  ChatModelStream (stream.ts)
  事件流 ──→ .text / .toolCalls / .reasoning / .usage / await AIMessage
```

`BaseChatModel._streamChatModelEvents` 默认通过 `convertChunksToEvents` 桥接旧协议，所以只实现了 `_streamResponseChunks` 的 provider 无需修改即可兼容新协议。

---

## 模型接入新流式协议的方式

**方式 A（推荐）**：覆盖 `_streamChatModelEvents`，直接产生 `ChatModelStreamEvent`：
```typescript
async *_streamChatModelEvents(messages, options, runManager) {
  yield { event: "message-start", id: "msg_001" };
  yield { event: "content-block-start", index: 0, content: { type: "text", text: "" } };
  // ... yield token by token ...
  yield { event: "content-block-finish", index: 0, content: { type: "text", text: "Hello!" } };
  yield { event: "message-finish", reason: "stop" };
}
```

**方式 B（兼容）**：覆盖 `_streamResponseChunks`，产生 `ChatGenerationChunk`（自动适配）。

---

## 消息内容版本

| 版本 | content 字段内容 | 特点 |
|------|----------------|------|
| v0（默认）| provider 特定格式 | 向后兼容；通过 `.contentBlocks` 懒解析 |
| v1 | 标准化 `ContentBlock[]` | 一致性好；通过 `LC_OUTPUT_VERSION=v1` 或 `outputVersion: "v1"` 开启 |

---

## 结构化输出流程

```
model.withStructuredOutput(schema, { method: "functionCalling" })

1. schema → JSON Schema
2. bindTools([{ type: "function", function: { name, parameters: schema } }])
3. Pipeline: llm → extract tool_calls → validate (如果是 Zod schema)
4. includeRaw=true: { raw: BaseMessage, parsed: RunOutput }
```
