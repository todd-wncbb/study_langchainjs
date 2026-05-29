# tracers/run_collector.ts 代码解释

## 概述

`run_collector.ts` 定义了 `RunCollectorCallbackHandler`，一个将追踪到的根 run 对象收集到内存数组中的回调处理器。它主要用于从 LangChain 调用中提取 Run 对象（包含 run ID），以便后续向 LangSmith 提交反馈（feedback）。

## 核心类分析

### `RunCollectorCallbackHandler`

```typescript
export class RunCollectorCallbackHandler extends BaseTracer {
  name = "run_collector";
  exampleId?: string;     // 关联的 LangSmith 示例 ID
  tracedRuns: Run[];      // 收集到的根 run 列表
}
```

**构造参数**：

```typescript
constructor({ exampleId }: { exampleId?: string } = {}) {
  super({ _awaitHandler: true });  // 同步模式
  this.exampleId = exampleId;
  this.tracedRuns = [];
}
```

`_awaitHandler: true`：确保 `persistRun` 在每个根 run 完成时立即执行（不延迟到后台）。

### `persistRun(run: BaseRun): Promise<void>`

```typescript
protected async persistRun(run: BaseRun): Promise<void> {
  const run_ = { ...run } as Run;
  run_.reference_example_id = this.exampleId;
  this.tracedRuns.push(run_);
}
```

`persistRun` 是 `BaseTracer` 中唯一必须实现的方法，当根 run（整个调用树）完成时被调用：
1. 复制 run 对象（`{ ...run }` 避免后续修改影响收集的数据）
2. 附加 `reference_example_id`（若提供了 exampleId）
3. 存入 `tracedRuns` 数组

## 主要使用场景

### 场景一：获取 Run ID 以提交反馈

```typescript
import { RunCollectorCallbackHandler } from "@langchain/core/tracers/run_collector";
import { Client } from "langsmith";

const collector = new RunCollectorCallbackHandler();

// 将收集器加入回调
const result = await chain.invoke(
  { question: "What is LangChain?" },
  { callbacks: [collector] }
);

// 获取 run ID
const runId = collector.tracedRuns[0]?.id;

// 用户反馈
if (runId) {
  const client = new Client();
  await client.createFeedback(runId, "helpfulness", {
    score: 1.0,
    comment: "Very helpful answer",
  });
}
```

### 场景二：在评估中关联示例

```typescript
// 在 LangSmith 评估中，将每个 run 关联到对应的示例
const collector = new RunCollectorCallbackHandler({
  exampleId: "example-uuid-123",  // LangSmith 数据集中的示例 ID
});

await chain.invoke(input, { callbacks: [collector] });

// collector.tracedRuns[0].reference_example_id === "example-uuid-123"
```

### 场景三：批量收集

```typescript
const collector = new RunCollectorCallbackHandler();

// 批量调用
await chain.batch(
  [{ q: "A" }, { q: "B" }, { q: "C" }],
  { callbacks: [collector] }
);

console.log(collector.tracedRuns.length);  // 3
console.log(collector.tracedRuns.map(r => r.id));  // 三个 run ID
```

## 设计说明

### 为何只收集根 run

`persistRun` 只在**根 run**完成时被调用（`BaseTracer._endTrace` 的行为），所以 `tracedRuns` 只包含顶层 run，而不是所有子 run（LLM 调用、工具调用等）。这简化了 run ID 的获取：`collector.tracedRuns[0].id` 就是整个调用链的 run ID。

若需要子 run 的 ID，可以通过 `tracedRuns[0].child_runs` 递归查找（根 run 完成时包含完整的子树）。

### 与 LangSmith 的协作

`RunCollectorCallbackHandler` 通常与 `LangChainTracer` 协同使用：
- `LangChainTracer` 负责将数据上传到 LangSmith（自动启用，通过环境变量）
- `RunCollectorCallbackHandler` 负责在内存中保存 run 引用，以便获取 run ID

```typescript
// 两个追踪器共存
const chain = myChain.withConfig({
  callbacks: [collector],  // 本地收集
  // LangChainTracer 会自动通过环境变量添加
});
```

## 与其他文件的关系

- **继承自**：`base.ts` 中的 `BaseTracer`
- **依赖**：`langsmith/schemas` — `BaseRun`, `Run` 类型
- **用户侧**：配合 LangSmith SDK (`langsmith` 包) 使用
- **特点**：所有追踪器中最简单的一个，仅收集数据，不输出任何流或日志
