# callbacks/dispatch/web.ts 代码解释

## 概述

`dispatch/web.ts` 实现了自定义事件派发的核心逻辑，同时兼容所有 JavaScript 环境（浏览器、Node.js、Edge Runtime）。与 `index.ts` 不同，它不依赖 Node.js 专有的 `async_hooks` API，因此可以在任何环境中使用，但需要**显式传入 `config` 参数**。

## 函数分析

### `dispatchCustomEvent(name, payload, config?)`

```typescript
export async function dispatchCustomEvent(
  name: string,
  payload: any,
  config?: RunnableConfig
) {
  if (config === undefined) {
    throw new Error(
      [
        "Unable to dispatch a custom event without a parent run id.",
        `"dispatchCustomEvent" can only be called from within an existing run...`,
        `\n\nIf you continue to see this error, please import and use`,
        `from "@langchain/core/callbacks/dispatch/web"`,
        "and explicitly pass in a config parameter.",
        ...
      ].join(" ")
    );
  }
  
  const callbackManager = await getCallbackManagerForConfig(config);
  const parentRunId = callbackManager?.getParentRunId();
  
  if (callbackManager !== undefined && parentRunId !== undefined) {
    await callbackManager.handleCustomEvent?.(name, payload, parentRunId);
  }
}
```

### 核心逻辑详解

#### 1. config 必须存在

Web 版本要求 `config` 不为 `undefined`。如果没有 config，则无法确定当前在哪个 run 的上下文中执行，自定义事件无法关联到正确的 run。

错误消息提供了清晰的指引，包括建议使用 `tool` 辅助构造器，因为 `tool()` 会自动传递 config。

#### 2. 获取 CallbackManager

```typescript
const callbackManager = await getCallbackManagerForConfig(config);
```

`getCallbackManagerForConfig` 从 `RunnableConfig` 中提取或重建 `CallbackManager`。

#### 3. 使用 parentRunId 作为当前 run ID

```typescript
const parentRunId = callbackManager?.getParentRunId();
await callbackManager.handleCustomEvent?.(name, payload, parentRunId);
```

**关键设计**：事件派发时使用的是 `parentRunId`（父 run ID），而非 `callbackManager` 自身的 run ID。

原因说明：
- `callbackManager` 是在当前组件（如 RunnableLambda）的**子上下文**中创建的，其 `_parentRunId` 指向外层的 run（即用户视角中"当前"正在执行的 run）
- 自定义事件应该附加到触发它的那个 run 上（LambdaRun 或 ToolRun），而不是内部子管理器上
- 这样在追踪系统中，自定义事件会出现在正确的 run 节点下

## 使用示例

### 在 RunnableLambda 中使用（Web 兼容方式）

```typescript
import { RunnableLambda } from "@langchain/core/runnables";
import { dispatchCustomEvent } from "@langchain/core/callbacks/dispatch/web";
import type { RunnableConfig } from "@langchain/core/runnables";

const myRunnable = RunnableLambda.from(
  async (input: string, config?: RunnableConfig) => {
    // 必须显式传入 config
    await dispatchCustomEvent("my_event", { value: input }, config);
    return input.toUpperCase();
  }
);
```

### 事件监听

```typescript
const result = await myRunnable.invoke("hello", {
  callbacks: [
    {
      handleCustomEvent: (eventName: string, data: any, runId: string) => {
        console.log(`Event "${eventName}" from run ${runId}:`, data);
        // 输出: Event "my_event" from run xxx: { value: "hello" }
      },
    },
  ],
});
```

## 两个版本的对比

| 特性 | `dispatch/web.ts` | `dispatch/index.ts` |
|------|-------------------|---------------------|
| 环境兼容性 | 所有环境（浏览器/Node/Edge） | 仅 Node.js |
| config 参数 | 必须显式传入 | 可省略（自动获取） |
| 依赖 `async_hooks` | 否 | 是 |
| 使用场景 | 浏览器/Edge/Lambda 函数 | Node.js 服务端 |

## 自定义事件在 streamEvents 中的作用

通过 `dispatchCustomEvent` 派发的事件，在 `Runnable.streamEvents()` 的输出中会出现为：

```javascript
{
  event: "on_custom_event",
  name: "my_event",      // 事件名
  run_id: "xxx",         // 关联的 run ID
  tags: [...],
  metadata: {...},
  data: { value: "hello" }  // payload
}
```

这使得流式事件监听可以接收工具/链内部的进度更新，实现细粒度的流式 UI 更新。

## 与其他文件的关系

- **被导入**：`dispatch/index.ts` 将实际派发委托给此文件
- **依赖**：
  - `../../runnables/config.js` — `RunnableConfig`, `getCallbackManagerForConfig`
- **消费方**：所有需要在执行过程中发送进度/状态事件的 Runnable 组件
