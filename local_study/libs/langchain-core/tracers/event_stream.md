# tracers/event_stream.ts 代码解释

## 概述

`event_stream.ts` 实现了 `EventStreamCallbackHandler`，它是 `Runnable.streamEvents()` 方法的底层驱动。该追踪器将 LangChain 执行过程转换为标准化的 `StreamEvent` 事件流，以 `on_[type]_(start|stream|end)` 格式命名，适合构建实时响应的 UI 或流式处理管道。

## 核心类型定义

### `StreamEventData`

```typescript
export type StreamEventData = {
  input?: any;    // 运行的输入（有时在 START 时可用，有时在 END 时才有）
  output?: any;   // 运行的输出（只在 END 时可用）
  chunk?: any;    // 单个流式输出片段（在 STREAM 事件中）
  error?: string; // 错误信息（仅失败时）
};
```

### `StreamEvent`

```typescript
export type StreamEvent = {
  event: string;   // 格式: on_[runnable_type]_(start|stream|end)
  name: string;    // Runnable 名称
  run_id: string;  // 此次执行的唯一 ID
  tags?: string[];
  metadata: Record<string, any>;
  data: StreamEventData;
};
```

**事件名称规则**：

| Runnable 类型 | 对应事件前缀 |
|--------------|------------|
| 非 Chat 的 LLM | `on_llm_` |
| Chat Model | `on_chat_model_` |
| Prompt Template | `on_prompt_` |
| Tool | `on_tool_` |
| 其他（Chain/Lambda 等） | `on_chain_` |

## `EventStreamCallbackHandler` 类

```typescript
export class EventStreamCallbackHandler
  extends BaseTracer
  implements CallbackHandlerPrefersStreaming
```

**实现 `CallbackHandlerPrefersStreaming`**：设置 `lc_prefer_streaming = true`，向上游 LLM 发出"请使用流式输出"的信号，确保 ChatModel 以 token 流方式响应。

### 构造函数

```typescript
constructor(fields?: EventStreamCallbackHandlerInput) {
  super({ _awaitHandler: true, ...fields });
  // 过滤配置
  this.includeNames = fields?.includeNames;
  this.includeTypes = fields?.includeTypes;
  this.includeTags = fields?.includeTags;
  this.excludeNames = fields?.excludeNames;
  this.excludeTypes = fields?.excludeTypes;
  this.excludeTags = fields?.excludeTags;
  
  // 创建 TransformStream 管道
  this.transformStream = new TransformStream({ flush: () => { ... } });
  this.writer = this.transformStream.writable.getWriter();
  this.receiveStream = IterableReadableStream.fromReadableStream(
    this.transformStream.readable
  );
}
```

**`_awaitHandler: true`**：追踪器必须等待每个事件处理完成（不能后台运行），确保事件顺序正确。

**TransformStream 管道**：
```
事件 → writer.write(event) → TransformStream → receiveStream（可异步迭代）
```

消费方通过 `for await (const event of handler)` 读取事件（实现了 `[Symbol.asyncIterator]`）。

### `_includeRun(run: RunInfo): boolean`

过滤逻辑：

```typescript
_includeRun(run: RunInfo): boolean {
  let include =
    this.includeNames === undefined &&
    this.includeTags === undefined &&
    this.includeTypes === undefined;
  
  // include 规则：名称/类型/标签匹配任一即包含
  if (this.includeNames !== undefined) include = include || this.includeNames.includes(run.name);
  if (this.includeTypes !== undefined) include = include || this.includeTypes.includes(run.runType);
  if (this.includeTags !== undefined) include = include || runTags.find(t => this.includeTags?.includes(t));
  
  // exclude 规则：名称/类型/标签匹配则排除（优先于 include）
  if (this.excludeNames !== undefined) include = include && !this.excludeNames.includes(run.name);
  if (this.excludeTypes !== undefined) include = include && !this.excludeTypes.includes(run.runType);
  if (this.excludeTags !== undefined) include = include && runTags.every(t => !this.excludeTags?.includes(t));
  
  return include;
}
```

默认（无过滤配置）：包含所有 run。

### `tapOutputIterable` 方法（流式拦截核心）

```typescript
async *tapOutputIterable<T>(runId: string, outputStream: AsyncGenerator<T>): AsyncGenerator<T>
```

这是 `streamEvents` 中最关键的机制：**在不改变数据流的前提下，拦截并转发流式输出**。

```
outputStream（原始 LLM 流）
      ↓ tapOutputIterable 拦截
   ┌──────────────────────────────────────┐
   │  for await (const chunk of stream):  │
   │    send(on_xxx_stream event)          │  → writer → receiveStream（下游消费）
   │    yield chunk                        │  → 原始流继续传递
   └──────────────────────────────────────┘
```

**防重复拦截**：通过 `tappedPromises` Map 确保同一个 run 只被拦截一次：
- 第一个拦截者：实际发送流事件
- 后续拦截者：只透传数据（不发送重复事件）

### on* 钩子的事件生成

以 `onLLMStart` 为例：

```typescript
async onLLMStart(run: Run): Promise<void> {
  const runName = assignName(run);
  const runType = run.inputs.messages !== undefined ? "chat_model" : "llm";
  const runInfo = { tags: run.tags, metadata: run.metadata, runType, name: runName };
  
  this.runInfoMap.set(run.id, runInfo);  // 记录 run 信息
  
  await this.send(
    {
      event: `on_${runType}_start`,
      name: runName,
      run_id: run.id,
      tags: run.tags,
      metadata: run.metadata ?? {},
      data: { input: run.inputs },
    },
    runInfo
  );
}
```

**`runInfoMap`**：存储每个活跃 run 的元信息（类型、名称、标签、元数据），用于后续的 stream/end 事件和过滤检查。

每类事件都有对应的 start/end 处理：

| 钩子 | 发送事件 | data 内容 |
|------|---------|---------|
| `onLLMStart` | `on_llm_start` / `on_chat_model_start` | `{ input: prompts/messages }` |
| `onLLMEnd` | `on_llm_end` / `on_chat_model_end` | `{ output: llmOutput, input }` |
| `onChainStart` | `on_chain_start` | `{ input }` |
| `onChainEnd` | `on_chain_end` | `{ output, input }` |
| `onToolStart` | `on_tool_start` | `{ input }` |
| `onToolEnd` | `on_tool_end` | `{ output, input }` |

**`sendEndEvent` 的特殊处理**：

```typescript
async sendEndEvent(payload: StreamEvent, run: RunInfo) {
  const tappedPromise = this.tappedPromises.get(payload.run_id);
  if (tappedPromise !== undefined) {
    void tappedPromise.then(() => {
      void this.send(payload, run);
    });
  } else {
    await this.send(payload, run);
  }
}
```

若该 run 的输出流已被 `tapOutputIterable` 拦截，end 事件需要等待流拦截完成后才发送，确保 stream 事件先于 end 事件到达消费方。

## 事件流示例

对于 `const result = await model.streamEvents("hello", { version: "v2" })`，事件序列：

```
{ event: "on_chat_model_start", name: "ChatOpenAI", data: { input: { messages: [...] } } }
{ event: "on_chat_model_stream", name: "ChatOpenAI", data: { chunk: AIMessageChunk("Hello") } }
{ event: "on_chat_model_stream", name: "ChatOpenAI", data: { chunk: AIMessageChunk(",") } }
{ event: "on_chat_model_stream", name: "ChatOpenAI", data: { chunk: AIMessageChunk(" world") } }
{ event: "on_chat_model_end", name: "ChatOpenAI", data: { output: AIMessage("Hello, world"), input: ... } }
```

对于包含工具调用的 Agent：

```
{ event: "on_chain_start", name: "AgentExecutor", data: { input: {...} } }
  { event: "on_chat_model_start", ... }
  { event: "on_chat_model_stream", data: { chunk: AIMessageChunk({tool_calls: [...]}) } }
  { event: "on_chat_model_end", ... }
  { event: "on_tool_start", name: "search", data: { input: { query: "..." } } }
  { event: "on_tool_end", name: "search", data: { output: "结果..." } }
  { event: "on_chat_model_start", ... }
  { event: "on_chat_model_stream", data: { chunk: AIMessageChunk("最终答案...") } }
  { event: "on_chat_model_end", ... }
{ event: "on_chain_end", name: "AgentExecutor", data: { output: {...} } }
```

## 与 `LogStreamCallbackHandler` 的对比

| 特性 | `EventStreamCallbackHandler` | `LogStreamCallbackHandler` |
|------|------------------------------|---------------------------|
| 事件格式 | `StreamEvent`（结构化） | `RunLog`（JSON Patch 累积） |
| 消费方式 | 直接监听标准化事件 | 重建/diff 运行状态 |
| 过滤支持 | 支持 include/exclude | 支持 include/exclude |
| 适用场景 | 实时 UI 更新、事件监听 | 调试、状态快照 |
| API 入口 | `runnable.streamEvents()` | `runnable.streamLog()` |
| 推荐状态 | 推荐使用（v2） | 旧版（考虑迁移到 streamEvents） |

## 与其他文件的关系

- **继承自**：`base.ts` 中的 `BaseTracer`
- **实现**：`callbacks/base.ts` 中的 `CallbackHandlerPrefersStreaming`
- **依赖**：
  - `../utils/stream.js` — `IterableReadableStream`
  - `../messages/ai.js` — `AIMessageChunk`
  - `../outputs.js` — `GenerationChunk`
- **被使用**：`runnables/base.ts` 中 `Runnable.streamEvents()` 方法内部创建此处理器
- **重新导出**：`log_stream.ts` 重新导出了 `StreamEvent` 和 `StreamEventData` 类型
