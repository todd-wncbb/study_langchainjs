# tracers/base.ts 代码解释

## 概述

`base.ts` 定义了 LangChain 追踪系统的核心抽象类 `BaseTracer`，以及用于表示执行记录的 `Run` 接口。`BaseTracer` 是所有具体追踪器的父类，它将 `BaseCallbackHandler` 的事件方法转换为结构化的 `Run` 树。

## 核心数据结构

### `Run` 接口

```typescript
export interface Run extends BaseRun {
  id: string;
  start_time: number;
  end_time?: number;
  execution_order: number;
  child_runs: this[];           // 子 run 列表（形成树结构）
  child_execution_order: number;
  events: Array<{
    name: string;
    time: string;
    kwargs?: Record<string, unknown>;
  }>;
  trace_id?: string;            // 整棵 run 树的 ID（根 run 的 ID）
  dotted_order?: string;        // LangSmith 用于排序的点分路径
  /** @internal */
  _serialized_start_time?: string;  // 微秒精度的时间字符串
}
```

**`child_runs` 的树形结构**：每个 `Run` 通过 `child_runs` 数组持有其子 `Run` 的引用，同时通过 `parent_run_id` 字段维持反向链接。这形成了一棵完整的执行树：

```
根 Run（Chain）
├── 子 Run（LLM）
├── 子 Run（Tool）
│   └── 子 Run（LLM，Tool 内部调用）
└── 子 Run（LLM，第二次调用）
```

**`dotted_order`**：LangSmith 专用的有序标识符，格式如 `20240101T000000000Z_uuid`，支持在分布式系统中对 run 进行时间排序。

**`trace_id`**：整个 run 树共享同一个 `trace_id`（即根 run 的 ID），用于在 LangSmith 中将同一次调用的所有 run 关联起来。

### `AgentRun` 接口

```typescript
export interface AgentRun extends Run {
  actions: AgentAction[];
}
```

带有 Agent 动作历史的特殊 Run 类型，用于追踪 Agent 的决策过程。

## `BaseTracer` 抽象类

```typescript
export abstract class BaseTracer extends BaseCallbackHandler
```

**继承关系**：继承 `BaseCallbackHandler`，实现所有生命周期事件处理方法，并将其转换为 `Run` 对象的操作。

### Run 存储

```typescript
/** @deprecated Use `runTreeMap` instead. */
protected runMap: Map<string, Run> = new Map();

protected runTreeMap: Map<string, RunTree> = new Map();
protected usesRunTreeMap = false;
```

两个并行的 Map 用于存储活跃的 run：
- `runMap`：传统方式，存储简单的 `Run` 对象（即将弃用）
- `runTreeMap`：新方式，存储 LangSmith `RunTree` 对象（支持更丰富的功能）

`usesRunTreeMap = false` 时使用 `runMap`，子类（如 `LangChainTracer`）可以设置为 `true` 使用 `runTreeMap`。

### `_addRunToRunMap(run: Run): Run`

这是 `BaseTracer` 最核心的方法，负责将新 run 加入追踪树：

```typescript
_addRunToRunMap(run: Run) {
  const { dottedOrder: currentDottedOrder, microsecondPrecisionDatestring } =
    convertToDottedOrderFormat(new Date(run.start_time).getTime(), run.id, run.execution_order);
  
  const storedRun = { ...run };
  const parentRun = this.getRunById(storedRun.parent_run_id);
  
  if (storedRun.parent_run_id !== undefined) {
    if (parentRun) {
      // 加入父 run 的子列表
      this._addChildRun(parentRun, storedRun);
      parentRun.child_execution_order = Math.max(...);
      storedRun.trace_id = parentRun.trace_id;  // 继承 trace_id
      if (parentRun.dotted_order !== undefined) {
        // 点分路径 = 父路径.当前路径
        storedRun.dotted_order = [parentRun.dotted_order, currentDottedOrder].join(".");
      }
    } else {
      // 找不到父 run（罕见情况），作为孤立 run 处理
      storedRun.parent_run_id = undefined;
    }
  } else {
    // 根 run：trace_id = 自身 ID
    storedRun.trace_id = storedRun.id;
    storedRun.dotted_order = currentDottedOrder;
  }
  
  // 存入 Map
  this.runMap.set(storedRun.id, storedRun);
  return storedRun;
}
```

**dotted_order 示例**：
```
根 Run：  "20240101T000001000Z_aaaaaaaa"
 ├── 子 Run1："20240101T000001000Z_aaaaaaaa.20240101T000002000Z_bbbbbbbb"
 └── 子 Run2："20240101T000001000Z_aaaaaaaa.20240101T000003000Z_cccccccc"
      └── 孙 Run："20240101T000001000Z_aaaaaaaa.20240101T000003000Z_cccccccc.20240101T000004000Z_dddddddd"
```

通过字典序排序 dotted_order 可以重建执行顺序。

### `_endTrace(run: Run)` 方法

```typescript
protected async _endTrace(run: Run): Promise<void> {
  const parentRun = run.parent_run_id !== undefined && this.getRunById(run.parent_run_id);
  if (parentRun) {
    // 更新父 run 的 child_execution_order
    parentRun.child_execution_order = Math.max(
      parentRun.child_execution_order,
      run.child_execution_order
    );
  } else {
    // 根 run 完成 → 持久化整棵树
    await this.persistRun(run);
  }
  await this.onRunUpdate?.(run);
  // 从活跃 Map 中移除
  this.runMap.delete(run.id);
}
```

**关键**：只有**根 run**（`parent_run_id` 为 undefined 的 run）完成时才会调用 `persistRun`。子 run 完成时不直接持久化，而是等待整棵树的根完成后一次性持久化。

这意味着 `persistRun` 接收到的是**完整的 run 树**（根 run 的 `child_runs` 包含所有子孙 run）。

### `_getExecutionOrder(parentRunId?)` 方法

```typescript
protected _getExecutionOrder(parentRunId: string | undefined): number {
  const parentRun = parentRunId !== undefined && this.getRunById(parentRunId);
  if (!parentRun) return 1;  // 根 run 从 1 开始
  return parentRun.child_execution_order + 1;  // 兄弟间递增
}
```

`execution_order` 表示在同一父 run 下的执行序号，用于区分并发或顺序执行的子 run。

### run 创建方法

每种类型的 run 都有对应的 `_createRunForXxxStart` 方法（同步）和 `handleXxxStart` 方法（异步）：

```typescript
// 同步创建（供 CallbackManager 在主线程调用）
_createRunForLLMStart(llm, prompts, runId, parentRunId, extraParams, tags, metadata, name): Run

// 异步处理（包含 onRunCreate 和 onLLMStart 回调）
async handleLLMStart(llm, prompts, runId, parentRunId, ...): Promise<Run> {
  const run = this.getRunById(runId) ?? this._createRunForLLMStart(...);
  await this.onRunCreate?.(run);
  await this.onLLMStart?.(run);
  return run;
}
```

**两步设计的原因**：`CallbackManager` 可以先同步调用 `_createRunFor*Start` 确保 run 存在（避免后台回调竞争），再异步调用 `handle*Start` 处理附加逻辑。

### 可重写的 on* 钩子

```typescript
onRunCreate?(run: Run): void | Promise<void>;
onRunUpdate?(run: Run): void | Promise<void>;
onLLMStart?(run: Run): void | Promise<void>;
onLLMEnd?(run: Run): void | Promise<void>;
onLLMError?(run: Run): void | Promise<void>;
onChainStart?(run: Run): void | Promise<void>;
onChainEnd?(run: Run): void | Promise<void>;
onChainError?(run: Run): void | Promise<void>;
onToolStart?(run: Run): void | Promise<void>;
onToolEnd?(run: Run): void | Promise<void>;
onToolError?(run: Run): void | Promise<void>;
onRetrieverStart?(run: Run): void | Promise<void>;
onRetrieverEnd?(run: Run): void | Promise<void>;
onRetrieverError?(run: Run): void | Promise<void>;
onAgentAction?(run: AgentRun): void | Promise<void>;
onAgentEnd?(run: Run): void | Promise<void>;
onText?(run: Run): void | Promise<void>;
onLLMNewToken?(run: Run, token: string, kwargs?: HandleLLMNewTokenCallbackFields): void | Promise<void>;
```

子类通过实现这些 `on*` 方法（而非 `handle*` 方法）来定制行为。`handle*` 方法负责维护 run 树结构，`on*` 钩子负责具体的处理逻辑。

### `persistRun(run: Run)` 抽象方法

```typescript
protected abstract persistRun(run: Run): Promise<void>;
```

子类**必须实现**此方法，定义如何持久化完整的 run 树：
- `ConsoleCallbackHandler`：不做任何持久化（只打印日志）
- `LangChainTracer`：上传到 LangSmith
- `RunCollectorCallbackHandler`：存入内存数组
- `EventStreamCallbackHandler` / `LogStreamCallbackHandler`：流式输出到 stream

## Run 树的完整生命周期

```
handleChainStart → _createRunForChainStart → _addRunToRunMap（root run）
    ↓
handleLLMStart → _createRunForLLMStart → _addRunToRunMap（child run，parent_run_id = root.id）
    ↓
handleLLMNewToken × N → run.events.push(...)
    ↓
handleLLMEnd → run.end_time = ..., run.outputs = ... → _endTrace（LLM run）
                 ↓ 有 parentRun → 只更新 parent.child_execution_order
    ↓
handleChainEnd → run.end_time = ..., run.outputs = ... → _endTrace（root run）
                  ↓ 无 parentRun → persistRun（完整树）
```

## 辅助函数

### `isBaseTracer(x: BaseCallbackHandler): x is BaseTracer`

```typescript
export function isBaseTracer(x: BaseCallbackHandler): x is BaseTracer {
  return typeof (x as BaseTracer)._addRunToRunMap === "function";
}
```

通过检查 `_addRunToRunMap` 方法存在与否判断是否为 `BaseTracer` 实例（用于 `CallbackManager` 中的优化路径）。

## 与其他文件的关系

- **继承自**：`../callbacks/base.ts` 中的 `BaseCallbackHandler`
- **被继承**：
  - `console.ts` — `ConsoleCallbackHandler`
  - `event_stream.ts` — `EventStreamCallbackHandler`
  - `log_stream.ts` — `LogStreamCallbackHandler`
  - `root_listener.ts` — `RootListenersTracer`
  - `run_collector.ts` — `RunCollectorCallbackHandler`
  - `tracer_langchain.ts` — `LangChainTracer`
- **依赖**：
  - `langsmith/schemas` — `BaseRun` 基础类型
  - `langsmith/run_trees` — `RunTree`, `convertToDottedOrderFormat`
