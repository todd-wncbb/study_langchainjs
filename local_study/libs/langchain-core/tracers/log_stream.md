# tracers/log_stream.ts 代码解释

## 概述

`log_stream.ts` 实现了 `LogStreamCallbackHandler`，它是 `Runnable.streamLog()` 方法的底层驱动。与 `EventStreamCallbackHandler` 的"事件流"模式不同，`LogStreamCallbackHandler` 以 **JSON Patch 增量更新**的方式输出 `RunLog`，消费方通过累积这些 patch 操作来重建完整的运行状态。

## 核心数据结构

### `LogEntry` 类型

```typescript
export type LogEntry = {
  id: string;          // 子 run 的 ID
  name: string;        // 组件名称
  type: string;        // 类型（prompt, chain, llm 等）
  tags: string[];
  metadata: Record<string, any>;
  start_time: string;  // ISO-8601 时间戳
  streamed_output: any[];      // 流式输出片段列表
  streamed_output_str: string[]; // 字符串形式的流式 token
  inputs?: any;                  // 输入（可能不可用）
  final_output?: any;            // 最终输出（run 完成后）
  end_time?: string;             // 结束时间（run 完成后）
};
```

### `RunState` 类型

```typescript
export type RunState = {
  id: string;
  streamed_output: any[];  // 根 run 的流式输出
  final_output?: any;
  logs: Record<string, LogEntry>;  // 所有子 run 的日志（键为名称）
  name: string;
  type: string;
};
```

`RunState` 是完整运行状态的快照，通过累积 JSON Patch 操作可以实时重建。

### `RunLogPatch` 和 `RunLog` 类

```typescript
export class RunLogPatch {
  ops: JSONPatchOperation[];  // JSON Patch 操作列表

  concat(other: RunLogPatch) {
    const ops = this.ops.concat(other.ops);
    const states = applyPatch({}, ops);  // 应用到空对象
    return new RunLog({ ops, state: states[states.length - 1].newDocument as RunState });
  }
}

export class RunLog extends RunLogPatch {
  state: RunState;  // 当前完整状态

  concat(other: RunLogPatch) {
    const ops = this.ops.concat(other.ops);
    const states = applyPatch(this.state, other.ops);  // 基于当前状态增量更新
    return new RunLog({ ops, state: states[states.length - 1].newDocument });
  }
}
```

**`RunLogPatch.concat` vs `RunLog.concat` 的区别**：
- `RunLogPatch.concat`：从空对象开始应用所有 ops（用于初始化）
- `RunLog.concat`：在已有 state 上增量应用新 ops（性能更好）

`RunLog.fromRunLogPatch(patch)` 静态方法：将纯 patch 转换为带有完整 state 的 RunLog。

## `LogStreamCallbackHandler` 类

```typescript
export class LogStreamCallbackHandler extends BaseTracer
  implements CallbackHandlerPrefersStreaming
```

### 关键内部状态

```typescript
private keyMapByRunId: Map<string, string> = new Map();  // runId → log key（名称）
private counterMapByRunName: Map<string, number> = new Map();  // 名称 → 计数（处理同名 run）
private _schemaFormat: SchemaFormat = "original";  // schema 格式："original" | "streaming_events"
```

**键名生成**：

```typescript
// 在 onRunCreate 中
const runName = assignName(run);
const counter = this.counterMapByRunName.get(runName) ?? 0;
this.counterMapByRunName.set(runName, counter + 1);
const key = counter === 0 ? runName : `${runName}:${counter}`;  // 同名时加序号
this.keyMapByRunId.set(run.id, key);
```

### `_addLog` 和 `_patchLog` 方法

`LogStreamCallbackHandler` 通过 `TransformStream` 管道输出 `RunLogPatch`：

```typescript
async _addLog(log: LogEntry) {
  const patch = new RunLogPatch({
    ops: [{ op: "add", path: `/logs/${log.id}`, value: log }],
  });
  await this.writer.write(patch);
}

async _patchLog(runId: string, ops: JSONPatchOperation[]) {
  const logKey = this.keyMapByRunId.get(runId);
  const patch = new RunLogPatch({
    ops: ops.map(op => ({ ...op, path: `/logs/${logKey}${op.path}` })),
  });
  await this.writer.write(patch);
}
```

每次状态变化都通过写入 `RunLogPatch` 到 stream 来传递。

### JSON Patch 操作示例

运行过程中，stream 会输出类似以下的 patch 序列：

```javascript
// 根 run 初始化
{ ops: [{ op: "replace", path: "", value: { id: "...", streamed_output: [], logs: {}, name: "RunnableSequence", type: "chain" } }] }

// 子 run 开始（LLM）
{ ops: [{ op: "add", path: "/logs/ChatOpenAI", value: { id: "...", name: "ChatOpenAI", type: "llm", ... } }] }

// 流式 token
{ ops: [{ op: "add", path: "/logs/ChatOpenAI/streamed_output_str/-", value: "Hello" }] }
{ ops: [{ op: "add", path: "/logs/ChatOpenAI/streamed_output_str/-", value: " world" }] }

// 子 run 结束
{ ops: [{ op: "add", path: "/logs/ChatOpenAI/final_output", value: {...} }] }
{ ops: [{ op: "add", path: "/logs/ChatOpenAI/end_time", value: "2024-01-01T..." }] }

// 根输出
{ ops: [{ op: "add", path: "/streamed_output/-", value: "Hello world" }] }
```

消费方可以通过累积这些 patch 来实时重建 `RunState`。

## `_getStandardizedInputs` 和 `_getStandardizedOutputs` 函数

这两个辅助函数根据 `schemaFormat` 参数标准化输入/输出的表示方式：

**`schemaFormat = "original"`**（旧版，streamLog 默认）：
- 输入按 run 类型特殊处理（LLM 返回 prompts，Retriever 返回 query 等）

**`schemaFormat = "streaming_events"`**（新版，与 streamEvents 一致）：
- 统一为 `{ input: ... }` 格式

## `SchemaFormat` 类型

```typescript
export type SchemaFormat = "original" | "streaming_events";
```

`LogStreamCallbackHandler` 内部有两种 schema 格式，以便在 `streamLog`（旧版）和作为 `streamEvents` 的底层（新版）中都能工作。

## 与 `EventStreamCallbackHandler` 的详细对比

### 数据模型差异

**EventStream 方式**（`streamEvents`）：
```javascript
// 每个事件独立，消费方直接处理
{ event: "on_llm_stream", name: "ChatOpenAI", data: { chunk: "Hello" } }
{ event: "on_llm_stream", name: "ChatOpenAI", data: { chunk: " world" } }
{ event: "on_llm_end", name: "ChatOpenAI", data: { output: "Hello world" } }
```

**LogStream 方式**（`streamLog`）：
```javascript
// JSON Patch 操作，消费方需要累积重建状态
{ ops: [{ op: "add", path: "/logs/ChatOpenAI/streamed_output_str/-", value: "Hello" }] }
{ ops: [{ op: "add", path: "/logs/ChatOpenAI/streamed_output_str/-", value: " world" }] }
{ ops: [{ op: "add", path: "/logs/ChatOpenAI/final_output", value: "Hello world" }] }
```

### 适用场景

- **`streamLog`（LogStream）**：当需要完整的运行状态快照（如调试界面、显示完整思维过程）
- **`streamEvents`（EventStream）**：当需要实时响应特定事件（如流式 UI 更新）

### 迁移建议

官方文档推荐从 `streamLog` 迁移到 `streamEvents`（v2），因为：
1. 事件格式更简洁直观
2. 不需要 JSON Patch 库处理
3. 更好的过滤支持

## 使用示例

```typescript
import { RunnableSequence } from "@langchain/core/runnables";

const chain = RunnableSequence.from([prompt, llm, parser]);

// streamLog 使用方式
const logStream = await chain.streamLog({ question: "What is AI?" });
let runLog;
for await (const patch of logStream) {
  if (runLog === undefined) {
    runLog = RunLog.fromRunLogPatch(patch);
  } else {
    runLog = runLog.concat(patch);
  }
  console.log(runLog.state);  // 当前完整状态
}

// 最终状态
console.log(runLog.state.final_output);
console.log(runLog.state.logs["ChatOpenAI"].streamed_output_str);
```

## 与其他文件的关系

- **继承自**：`base.ts` 中的 `BaseTracer`
- **实现**：`callbacks/base.ts` 中的 `CallbackHandlerPrefersStreaming`
- **依赖**：
  - `../utils/fast-json-patch/index.js` — `applyPatch`
  - `event_stream.ts` — 重新导出 `StreamEvent`, `StreamEventData` 类型
- **被使用**：`runnables/base.ts` 中 `Runnable.streamLog()` 方法
