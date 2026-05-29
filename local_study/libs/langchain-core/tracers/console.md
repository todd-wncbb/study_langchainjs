# tracers/console.ts 代码解释

## 概述

`console.ts` 定义了 `ConsoleCallbackHandler`，一个将 LangChain 执行过程以彩色格式打印到控制台的追踪器。它是开发调试时最直观的工具，无需任何外部服务即可实时查看执行流程。

## 核心类分析

### `ConsoleCallbackHandler`

```typescript
export class ConsoleCallbackHandler extends BaseTracer {
  name = "console_callback_handler" as const;
}
```

继承自 `BaseTracer`，实现了各类 `on*` 钩子方法用于打印日志。

### 辅助工具

#### ANSI 颜色样式

```typescript
const styles = {
  bold: { open: "[1m", close: "[22m" },
  color: {
    grey: { open: "[90m", close: "[39m" },
    green: { open: "[32m", close: "[39m" },
    cyan: { open: "[36m", close: "[39m" },
    red: { open: "[31m", close: "[39m" },
    blue: { open: "[34m", close: "[39m" },
  },
};
```

使用 ANSI 转义码实现彩色输出：
- 绿色 → 开始事件（start）
- 青色 → 结束事件（end）
- 红色 → 错误事件（error）
- 蓝色 → Agent 动作
- 灰色 → 面包屑路径

#### `elapsed(run: Run): string`

```typescript
function elapsed(run: Run): string {
  if (!run.end_time) return "";
  const elapsed = run.end_time - run.start_time;
  if (elapsed < 1000) return `${elapsed}ms`;
  return `${(elapsed / 1000).toFixed(2)}s`;
}
```

计算 run 的执行时长，小于 1 秒显示毫秒，否则显示秒（保留两位小数）。

#### `formatKVMapItem(value: unknown): string`

格式化输出值：字符串直接 trim，null/undefined 保留，其他尝试 JSON 序列化。

#### `tryJsonStringify(obj, fallback): string`

安全的 JSON 序列化，失败时返回 fallback 字符串。

### 面包屑（Breadcrumbs）机制

```typescript
getParents(run: Run): Run[] {
  const parents: Run[] = [];
  let currentRun = run;
  while (currentRun.parent_run_id) {
    const parent = this.runMap.get(currentRun.parent_run_id);
    if (parent) {
      parents.push(parent);
      currentRun = parent;
    } else break;
  }
  return parents;
}

getBreadcrumbs(run: Run): string {
  const parents = this.getParents(run).reverse();  // 从根到当前
  const string = [...parents, run]
    .map((parent, i, arr) => {
      const name = `${parent.execution_order}:${parent.run_type}:${parent.name}`;
      return i === arr.length - 1 ? wrap(styles.bold, name) : name;  // 当前 run 加粗
    })
    .join(" > ");
  return wrap(color.grey, string);
}
```

面包屑格式：`[1:chain:RunnableSequence > 2:llm:ChatOpenAI]`

- 格式：`执行序号:类型:名称`
- 当前 run 加粗显示
- 整体呈灰色（减少视觉噪音）

### 各类事件的日志输出

#### Chain 事件

```
[chain/start]  [1:chain:MyChain] Entering Chain run with input: {"input": "hello"}
[chain/end]    [1:chain:MyChain] [1.23s] Exiting Chain run with output: {"output": "world"}
[chain/error]  [1:chain:MyChain] [0.5s] Chain run errored with error: "Error: something went wrong"
```

#### LLM 事件

```
[llm/start]    [1:chain:MyChain > 2:llm:ChatOpenAI] Entering LLM run with input: {"prompts": ["..."]}
[llm/end]      [1:chain:MyChain > 2:llm:ChatOpenAI] [2.1s] Exiting LLM run with output: {...}
[llm/error]    [1:chain:MyChain > 2:llm:ChatOpenAI] [0.1s] LLM run errored with error: "..."
```

#### Tool 事件

```
[tool/start]   [1:chain:AgentExecutor > 3:tool:search] Entering Tool run with input: "LangChain"
[tool/end]     [1:chain:AgentExecutor > 3:tool:search] [0.8s] Exiting Tool run with output: "..."
[tool/error]   [1:chain:AgentExecutor > 3:tool:search] [0.2s] Tool run errored with error: "..."
```

#### Retriever 事件

```
[retriever/start]   [1:chain:RAGChain > 4:retriever:VectorStoreRetriever] Entering Retriever run with input: {"query": "..."}
[retriever/end]     [1:chain:RAGChain > 4:retriever:VectorStoreRetriever] [0.3s] Exiting Retriever run with output: {...}
```

#### Agent Action 事件

```
[agent/action] [1:chain:AgentExecutor] Agent selected action: {"tool": "search", "toolInput": "..."}
```

注意：Agent Action 使用蓝色，是所有事件中唯一的蓝色，视觉上易于识别。

### `persistRun(_run: Run): Promise<void>`

```typescript
protected persistRun(_run: Run) {
  return Promise.resolve();
}
```

`ConsoleCallbackHandler` 不需要持久化，因为它通过 `on*` 钩子实时打印，而非在 run 完成后批量处理。

## 日志格式总结

| 事件 | 颜色 | 包含时间 | 内容 |
|------|------|---------|------|
| */start | 绿色 | 否 | 输入内容 |
| */end | 青色 | 是 | 输出内容 |
| */error | 红色 | 是 | 错误信息 |
| agent/action | 蓝色 | 否 | 选择的 Action |

## 启用方式

### 方式一：通过 verbose 选项（自动启用）

```typescript
const llm = new ChatOpenAI({ verbose: true });
// 或
const chain = myChain.withConfig({ verbose: true });
```

当 `verbose=true` 时，`CallbackManager.configure` 会自动添加 `ConsoleCallbackHandler`。

### 方式二：通过环境变量

```bash
LANGCHAIN_VERBOSE=true node my-app.js
```

### 方式三：手动添加

```typescript
import { ConsoleCallbackHandler } from "@langchain/core/tracers/console";

const llm = new ChatOpenAI({
  callbacks: [new ConsoleCallbackHandler()],
});
```

## 与其他文件的关系

- **继承自**：`base.ts` 中的 `BaseTracer`
- **被导入**：`callbacks/manager.ts` 中，当检测到 `verbose=true` 时自动创建实例
- **特点**：追踪器中唯一不需要外部服务的实现，适合本地开发调试
