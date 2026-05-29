# callbacks 模块总览

## 模块职责

`callbacks` 模块是 LangChain 可观测性（observability）和事件驱动编程的基础设施。它通过**发布-订阅模式**，在 LLM、Chain、Tool、Retriever 等组件的执行过程中发布生命周期事件，并将这些事件广播给所有注册的处理器（如日志记录器、追踪器、监控系统）。

## 文件结构

```
callbacks/
├── base.ts          # 回调处理器的抽象基类和接口定义
├── manager.ts       # CallbackManager 核心实现
├── promises.ts      # 异步回调管理工具（重新导出）
└── dispatch/
    ├── index.ts     # 自定义事件派发（Node.js，支持自动上下文）
    └── web.ts       # 自定义事件派发（通用，需显式 config）
```

## 核心架构

```
用户代码
    ↓ 传入 callbacks
RunnableConfig { callbacks: [...] }
    ↓
CallbackManager.configure(inheritableHandlers, localHandlers, ...)
    ↓
CallbackManager（聚合所有处理器）
    ↓ 在各组件执行时触发
BaseCallbackHandler（接口）
    ├── ConsoleCallbackHandler（打印日志）
    ├── LangChainTracer（LangSmith 追踪）
    ├── EventStreamCallbackHandler（streamEvents）
    ├── LogStreamCallbackHandler（streamLog）
    ├── RunCollectorCallbackHandler（收集 Run 对象）
    └── 用户自定义处理器
```

## CallbackManager 与 Runnable 的集成

每个 `Runnable` 在执行时都会经历以下回调流程：

```typescript
// Runnable._callWithConfig 内部（简化示意）
const callbackManager = CallbackManager.configure(
  config.callbacks,    // 用户传入的（可继承）
  this.callbacks,      // 组件本身的（本地）
  config.tags,
  this.tags,
  config.metadata,
  this.metadata,
  { verbose: this.verbose }
);

// 开始事件
const runManager = await callbackManager?.handleChainStart(this.toJSON(), inputs, runId);

try {
  // 执行组件逻辑
  const output = await this._invoke(input, runManager?.getChild());
  // 结束事件
  await runManager?.handleChainEnd(output);
  return output;
} catch (e) {
  // 错误事件
  await runManager?.handleChainError(e);
  throw e;
}
```

### 可继承处理器的传播

```
调用 chain.invoke(input, { callbacks: [tracer] })
    ↓
CallbackManager（tracer 作为可继承处理器）
    ↓
Chain.handleChainStart → CallbackManagerForChainRun
    ↓
runManager.getChild() → 子 CallbackManager（包含 tracer）
    ↓
子 LLM 的 handleLLMStart → CallbackManagerForLLMRun（也有 tracer）
```

处理器被自动传播到所有嵌套的子 run 中，无需用户手动为每个组件配置回调。

## Run 生命周期事件

### LLM/ChatModel 事件流

```
handleLLMStart / handleChatModelStart
    ↓（流式时）
handleLLMNewToken × N  或  handleChatModelStreamEvent × N
    ↓
handleLLMEnd（成功）或 handleLLMError（失败）
```

### Chain/Runnable 事件流

```
handleChainStart
    ↓（执行中可能有）
handleText × N
    ↓（Agent 执行中）
handleAgentAction × N
handleAgentEnd（最终）
    ↓
handleChainEnd（成功）或 handleChainError（失败）
```

### Tool 事件流

```
handleToolStart
    ↓（流式工具）
handleToolEvent × N
    ↓
handleToolEnd（成功）或 handleToolError（失败）
```

## 自定义事件

### 在组件内派发

```typescript
import { dispatchCustomEvent } from "@langchain/core/callbacks/dispatch";

// Node.js 中（自动获取上下文）
await dispatchCustomEvent("processing", { progress: 50 });

// 浏览器/Edge 中（显式传 config）
import { dispatchCustomEvent } from "@langchain/core/callbacks/dispatch/web";
await dispatchCustomEvent("processing", { progress: 50 }, config);
```

### 监听自定义事件

```typescript
const result = await myChain.invoke(input, {
  callbacks: [{
    handleCustomEvent: (eventName, data, runId) => {
      if (eventName === "processing") {
        updateProgressBar(data.progress);
      }
    }
  }]
});
```

## 异步回调模式

### 后台模式（默认，`awaitHandlers=false`）

```
组件执行 ──────────────────────────→ 完成
              ↓ 触发
         handleXxx → consumeCallback → 加入后台队列（不阻塞）
                                         ↓（稍后）
                                    Promise 执行完成
```

适合：日志、监控等不影响主流程的处理器。

### 同步模式（`awaitHandlers=true`）

```
组件执行 ──→ handleXxx ──→ await 处理器完成 ──→ 继续执行
```

适合：需要保证顺序的处理器，或 `raiseError=true` 的处理器。

## 全局配置

| 环境变量 | 说明 |
|---------|------|
| `LANGCHAIN_CALLBACKS_BACKGROUND=false` | 禁用后台模式，所有回调变为同步 |
| `LANGCHAIN_VERBOSE=true` | 启用 `ConsoleCallbackHandler` |
| `LANGCHAIN_TRACING_V2=true` | 启用 LangSmith 追踪 |
| `LANGCHAIN_PROJECT=<name>` | 指定 LangSmith 项目名称 |

## 创建自定义回调处理器

```typescript
import { BaseCallbackHandler } from "@langchain/core/callbacks/base";

class MyHandler extends BaseCallbackHandler {
  name = "my_handler";

  // 只监听需要的事件
  async handleLLMEnd(output) {
    console.log("LLM 完成，输出 tokens:", output.llmOutput?.tokenUsage);
  }

  async handleChainError(err) {
    await sendAlert(`Chain 出错: ${err.message}`);
  }
}

// 使用
const chain = myChain.withConfig({ callbacks: [new MyHandler()] });
```

或使用快捷方法：
```typescript
import { CallbackManager } from "@langchain/core/callbacks/manager";

const manager = CallbackManager.fromHandlers({
  handleLLMNewToken: (token) => process.stdout.write(token),
});
```

## 与其他模块的关系

- **上游**（提供基础设施）：`runnables/` 在 `_callWithConfig` 中构建和传播 CallbackManager
- **下游**（被消费）：`tracers/` 中所有追踪器都实现了 `BaseCallbackHandler`
- **平行**：`tools/index.ts` 在工具执行时使用回调系统
- **单例层**：`singletons/callbacks.js` 管理后台 Promise 队列
