# language_models/chat_models.ts — Chat Model 基类

## 文件概述

`chat_models.ts` 实现了所有"对话模型"（Chat Model，即接受消息列表、返回消息的模型）的基类 `BaseChatModel`。它处理了流式输出、缓存查询、回调生命周期、结构化输出等核心逻辑。所有具体的 Chat Model（如 ChatOpenAI、ChatAnthropic）都继承此类。

---

## 重要类型

### `BaseChatModelParams`

```typescript
type BaseChatModelParams = BaseLanguageModelParams & {
  disableStreaming?: boolean;  // 强制禁用流式，stream() 会退化为 invoke()
  outputVersion?: "v0" | "v1"; // 消息内容格式版本
}
```

`outputVersion`：
- `"v0"`（默认）：`content` 字段保留 provider 特定格式（通过 `.contentBlocks` 懒解析）
- `"v1"`：`content` 字段直接存储标准化格式（与 `.contentBlocks` 一致）

也可通过环境变量 `LC_OUTPUT_VERSION=v1` 全局开启 v1。

### `BindToolsInput`

```typescript
type BindToolsInput = 
  | StructuredToolInterface
  | Record<string, any>
  | ToolDefinition
  | RunnableToolLike
  | StructuredToolParams;
```

`bindTools()` 的参数类型，支持多种工具定义格式。

### `LangSmithParams`

```typescript
type LangSmithParams = {
  ls_provider?: string;    // 如 "OpenAI"
  ls_model_name?: string;
  ls_model_type: "chat";
  ls_temperature?: number;
  ls_max_tokens?: number;
  ls_stop?: Array<string>;
  ls_integration?: string; // 固定为 "langchain_chat_model"
}
```

用于 LangSmith tracing 的标准化参数。

---

## BaseChatModel 类

### 抽象方法（子类必须实现）

#### `_llmType(): string`
返回唯一标识此模型类型的字符串，如 `"openai"`。

#### `_generate(messages, options, runManager?): Promise<ChatResult>`
核心推理方法，接收消息列表，返回 `ChatResult`（包含 `generations` 数组，每个 `ChatGeneration` 有 `.message` 和 `.text`）。

### 可选实现

#### `_streamResponseChunks(messages, options, runManager?): AsyncGenerator<ChatGenerationChunk>`
流式输出的旧协议。默认 `throw new Error("Not implemented.")`，子类覆盖后自动获得流式能力。

#### `_streamChatModelEvents(messages, options, runManager?): AsyncGenerator<ChatModelStreamEvent>`
流式输出的**新协议**（基于事件驱动，见 `event.ts`）。默认通过 `convertChunksToEvents` 桥接旧的 `_streamResponseChunks`。

#### `bindTools?(tools, kwargs?): Runnable`
绑定工具到模型，返回新的可调用 Runnable。不实现则 `withStructuredOutput` 会报错。

### 主要公开方法

#### `invoke(input, options?): Promise<OutputMessageType>`

```
input → _convertInputToPromptValue → generatePrompt → ChatGeneration → message
```

#### `streamV2(input, options?): ChatModelStream`

新版流式接口，返回 `ChatModelStream` 对象（既是 `AsyncIterable<ChatModelStreamEvent>` 也是 `PromiseLike<AIMessage>`）：

```typescript
const stream = model.streamV2([{ role: "user", content: "Hello" }]);

// 方式一：流式读文字
for await (const token of stream.text) {
  process.stdout.write(token);
}

// 方式二：等待完整消息
const message = await stream;
```

#### `generate(messages[][], options?, callbacks?): Promise<LLMResult>`

批量生成，处理缓存逻辑的主入口：
1. 有缓存 → `_generateCached()` 找缓存命中项
2. 未命中 → `_generateUncached()` 实际调用模型
3. 将结果存入缓存

#### `withStructuredOutput(schema, config?)`

基类实现（通过 function calling）：
1. 把 schema 转为 JSON Schema
2. 调用 `bindTools([{ type: "function", function: {...} }])`
3. 管道：`llm → RunnableLambda(extract tool_calls)`
4. 可选 `includeRaw: true` 包装为 `{ raw, parsed }` 格式

### 流式处理机制

`_generateUncached` 根据 handlers 智能选择路径：

```
有 ChatModelStreamEvent handler && _streamChatModelEvents 已覆盖
  → 使用新事件协议路径

有普通 streaming handler && _streamResponseChunks 已覆盖
  → 使用旧 chunk 路径

否则
  → 并行调用 _generate（非流式）
```

---

## SimpleChatModel 类

```typescript
abstract class SimpleChatModel<...> extends BaseChatModel<...>
```

更简化的基类，只需实现 `_call(messages, options, runManager?): Promise<string>`（返回纯文本），不需要构造 `ChatResult`。适合简单场景。

---

## `_formatForTracing(messages)`

私有函数，将消息中的 URL/Base64 图像内容转换为 OpenAI 图像格式，避免大型二进制数据污染 tracing 记录。

---

## 关键设计思路

1. **双协议兼容**：新的 `_streamChatModelEvents` 协议与旧的 `_streamResponseChunks` 并存，旧代码不需要改变。

2. **缓存透明**：子类不需要关心缓存，`generate` 自动处理缓存查询和写入。

3. **outputVersion**：v0 保留 provider 格式以向后兼容，v1 统一格式方便序列化；通过环境变量可全局切换。

4. **LangSmith 集成**：`getLsParamsWithDefaults` 确保即使子类完全重写 `getLsParams`，也会带上 `ls_integration` 标签。

---

## 与其他文件的关系

| 文件 | 关系 |
|------|------|
| `language_models/base.ts` | 继承 `BaseLanguageModel` |
| `language_models/stream.ts` | `ChatModelStream`，`streamV2` 返回值 |
| `language_models/event.ts` | `ChatModelStreamEvent`，新流式协议 |
| `language_models/compat.ts` | `convertChunksToEvents`，旧→新协议桥接 |
| `language_models/structured_output.ts` | `assembleStructuredOutputPipeline` |
| `outputs.ts` | `ChatResult`, `ChatGeneration`, `ChatGenerationChunk` |
| `callbacks/manager.ts` | `CallbackManagerForLLMRun`，生命周期事件 |
| `messages/ai.ts` | `AIMessage`, `AIMessageChunk` |
