# tracers 模块总览

## 模块职责

`tracers` 模块实现了 LangChain 的可观测性（observability）基础设施。所有追踪器都继承自 `BaseTracer`（它实现了 `BaseCallbackHandler`），通过回调系统接收执行事件，并将其转换为结构化的 `Run` 树——对执行过程的完整记录。

## 文件结构

```
tracers/
├── base.ts              # BaseTracer：Run 树构建和维护
├── console.ts           # ConsoleCallbackHandler：控制台彩色日志
├── event_stream.ts      # EventStreamCallbackHandler：streamEvents() 驱动
├── log_stream.ts        # LogStreamCallbackHandler：streamLog() 驱动（JSON Patch）
├── root_listener.ts     # RootListenersTracer：withListeners() 驱动
├── run_collector.ts     # RunCollectorCallbackHandler：收集 Run 对象
└── tracer_langchain.ts  # LangChainTracer：LangSmith 集成
```

## 继承层次

```
BaseCallbackHandler（callbacks/base.ts）
└── BaseTracer（tracers/base.ts）
    ├── ConsoleCallbackHandler      (console.ts)
    ├── EventStreamCallbackHandler  (event_stream.ts)  ── streamEvents()
    ├── LogStreamCallbackHandler    (log_stream.ts)    ── streamLog()
    ├── RootListenersTracer         (root_listener.ts) ── withListeners()
    ├── RunCollectorCallbackHandler (run_collector.ts) ── 收集 RunID
    └── LangChainTracer             (tracer_langchain.ts) ── LangSmith
```

## `BaseTracer` 的 Run 树结构

`BaseTracer` 的核心是将扁平的 callback 事件流重建为树形的 `Run` 结构：

```
run_id: "root"         (Chain, execution_order=1)
├── parent_run_id=root
│   run_id: "llm1"    (LLM, execution_order=2)
├── parent_run_id=root
│   run_id: "tool1"   (Tool, execution_order=3)
│   └── parent_run_id=tool1
│       run_id: "llm2" (LLM, execution_order=4, 工具内调用)
└── parent_run_id=root
    run_id: "llm3"    (LLM, execution_order=5)
```

每个 `Run` 的关键字段：
- `id`：唯一标识符（UUID）
- `parent_run_id`：父 run 的 ID（根 run 无此字段）
- `child_runs`：子 run 数组（形成树）
- `trace_id`：整棵树共享（= 根 run ID）
- `dotted_order`：LangSmith 时间排序键（点分路径格式）
- `execution_order`：在同一父 run 下的顺序号

### `persistRun` 的触发时机

`BaseTracer._endTrace` 只在**根 run**完成时调用 `persistRun`，传入包含完整子树的根 run 对象：

```
handleChainEnd（根 run）→ _endTrace → 无 parentRun → persistRun(完整树)
handleLLMEnd（子 run） → _endTrace → 有 parentRun → 只更新 parent.child_execution_order
```

各追踪器的 `persistRun` 实现：

| 追踪器 | persistRun 行为 |
|--------|----------------|
| `ConsoleCallbackHandler` | 空（通过 on* 实时打印） |
| `LangChainTracer` | 空（通过 onRunCreate/Update 实时上传） |
| `RunCollectorCallbackHandler` | 存入 `tracedRuns[]` 数组 |
| `EventStreamCallbackHandler` | 空（通过 on* 实时发送事件） |
| `RootListenersTracer` | 空（通过 onRunUpdate 触发回调） |

## event_stream 与 log_stream 的核心区别

### 数据模型

**`event_stream`（StreamEvents，推荐）**：
```javascript
// 每个事件独立，格式固定
{ event: "on_chat_model_start", name: "ChatOpenAI", data: { input: {...} } }
{ event: "on_chat_model_stream", name: "ChatOpenAI", data: { chunk: "Hello" } }
{ event: "on_chat_model_end", name: "ChatOpenAI", data: { output: {...} } }
```

**`log_stream`（RunLog，旧版）**：
```javascript
// JSON Patch 增量操作，需累积重建状态
{ ops: [{ op: "replace", path: "", value: { id: "..", logs: {}, streamed_output: [] } }] }
{ ops: [{ op: "add", path: "/logs/ChatOpenAI", value: { name: "...", type: "llm", ... } }] }
{ ops: [{ op: "add", path: "/logs/ChatOpenAI/streamed_output_str/-", value: "Hello" }] }
```

### 消费方式

```typescript
// event_stream 消费
for await (const event of chain.streamEvents(input, { version: "v2" })) {
  if (event.event === "on_chat_model_stream") {
    process.stdout.write(event.data.chunk.content);
  }
}

// log_stream 消费
let runLog;
for await (const patch of chain.streamLog(input)) {
  runLog = runLog ? runLog.concat(patch) : RunLog.fromRunLogPatch(patch);
}
console.log(runLog.state.final_output);
```

### 选择建议

| 场景 | 推荐 |
|------|------|
| 实时流式 UI 更新 | `streamEvents`（event_stream）|
| 细粒度事件过滤 | `streamEvents` + include/exclude |
| 查看完整运行状态快照 | `streamLog`（log_stream）|
| 调试复杂管道 | `streamLog` 或 verbose 日志 |

官方建议：优先使用 `streamEvents`，`streamLog` 主要为向后兼容保留。

## 各追踪器的功能对比

| 追踪器 | 输出目标 | 适用场景 | 自动启用 |
|--------|---------|---------|---------|
| `ConsoleCallbackHandler` | 控制台 | 本地调试 | `verbose=true` |
| `LangChainTracer` | LangSmith 云平台 | 生产监控、评估 | 环境变量 |
| `EventStreamCallbackHandler` | TransformStream | 实时 UI 流式更新 | `streamEvents()` 调用 |
| `LogStreamCallbackHandler` | TransformStream | 运行状态快照 | `streamLog()` 调用 |
| `RootListenersTracer` | 用户回调 | 轻量级生命周期钩子 | `withListeners()` 调用 |
| `RunCollectorCallbackHandler` | 内存数组 | 获取 RunID 提交反馈 | 手动添加 |

## 追踪系统的全局配置

| 方式 | 效果 |
|------|------|
| `LANGCHAIN_TRACING_V2=true` + `LANGCHAIN_API_KEY` | 自动启用 LangSmith 追踪 |
| `LANGCHAIN_VERBOSE=true` | 自动启用控制台日志 |
| `LANGCHAIN_PROJECT=myproject` | 指定 LangSmith 项目名 |
| `LANGCHAIN_CALLBACKS_BACKGROUND=false` | 所有追踪变为同步（调试用） |

## 与 LangSmith 的集成架构

```
LangChain 执行
    ↓
CallbackManager.configure
    ↓ 自动添加（当 LANGCHAIN_TRACING_V2=true）
LangChainTracer（实时上传每个 run 的 create/update）
    ↓ HTTP/WebSocket
LangSmith API
    ↓
LangSmith 平台（追踪可视化、评估、监控）
```

## 与其他模块的关系

- **上游**：`callbacks/manager.ts` — 创建并管理追踪器实例
- **协作**：`runnables/base.ts` — `streamEvents()` 创建 `EventStreamCallbackHandler`，`streamLog()` 创建 `LogStreamCallbackHandler`
- **外部**：`langsmith` SDK — `RunTree`, `Client` 等 LangSmith 集成
