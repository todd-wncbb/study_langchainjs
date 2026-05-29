# callbacks/dispatch/index.ts 代码解释

## 概述

`dispatch/index.ts` 是 Node.js 环境下的自定义事件派发入口文件。它初始化了 `AsyncLocalStorage` 全局单例（用于自动传播回调上下文），并提供了 `dispatchCustomEvent` 函数，允许在任何 Runnable 执行过程中派发用户自定义事件。

## 文件分析

```typescript
/* __LC_ALLOW_ENTRYPOINT_SIDE_EFFECTS__ */

import { AsyncLocalStorage } from "node:async_hooks";
import { dispatchCustomEvent as dispatchCustomEventWeb } from "./web.js";
import { type RunnableConfig, ensureConfig } from "../../runnables/config.js";
import { AsyncLocalStorageProviderSingleton } from "../../singletons/index.js";

AsyncLocalStorageProviderSingleton.initializeGlobalInstance(
  new AsyncLocalStorage()
);
```

### 副作用初始化

文件顶部有一个重要的**副作用**：导入此模块时，会立即初始化 `AsyncLocalStorage` 全局实例。

`/* __LC_ALLOW_ENTRYPOINT_SIDE_EFFECTS__ */` 注释是 LangChain 的特殊标记，告知打包工具（如 Rollup/webpack）这个文件的副作用是有意为之的，不应被 tree-shake 掉。

**为什么需要初始化 AsyncLocalStorage**：
- `AsyncLocalStorage`（来自 Node.js `async_hooks` 模块）是 Node.js 独有的 API
- 它允许在异步调用链中自动传播上下文，无需显式传参
- 初始化后，LangChain 可以自动从当前异步上下文中提取回调配置

## `dispatchCustomEvent` 函数

```typescript
export async function dispatchCustomEvent(
  eventName: string,
  payload: any,
  config?: RunnableConfig
) {
  const ensuredConfig = ensureConfig(config);
  await dispatchCustomEventWeb(eventName, payload, ensuredConfig);
}
```

**功能**：派发用户自定义事件，在当前执行链路的所有回调处理器上触发 `handleCustomEvent`。

**与 Web 版本的差异**：
- Web 版本（`dispatch/web.ts`）：必须显式传入 `config` 参数
- Node.js 版本（此文件）：`config` 可选；若未传，可通过 `AsyncLocalStorage` 从当前异步上下文自动获取

**`ensureConfig(config)` 的作用**：
- 若 `config` 未传，从 `AsyncLocalStorage` 中读取当前运行上下文的配置
- 若 `config` 已传，确保其包含必要字段（如 `runId` 等）

## 使用场景

### 场景一：在工具中派发事件（Node.js）

```typescript
import { dispatchCustomEvent } from "@langchain/core/callbacks/dispatch";

const myTool = tool(
  async (input) => {
    // 不需要显式传入 config，AsyncLocalStorage 自动获取上下文
    await dispatchCustomEvent("tool_progress", { stage: "fetching_data" });
    const data = await fetchData(input.query);
    await dispatchCustomEvent("tool_progress", { stage: "processing" });
    return data;
  },
  { name: "fetch_data", ... }
);
```

### 场景二：在 RunnableLambda 中派发事件

```typescript
import { RunnableLambda } from "@langchain/core/runnables";
import { dispatchCustomEvent } from "@langchain/core/callbacks/dispatch";

const processer = RunnableLambda.from(async (input: string) => {
  await dispatchCustomEvent("processing_step", { input });
  // ... 处理逻辑
  return result;
});

// 监听自定义事件
const result = await processer.invoke("hello", {
  callbacks: [{
    handleCustomEvent: (name, payload) => {
      console.log(`Custom event: ${name}`, payload);
    }
  }]
});
```

## 与 web.ts 的关系

此文件是 `web.ts` 的 Node.js 增强版：
- 添加了 `AsyncLocalStorage` 初始化
- 使 `config` 参数可选（通过自动上下文获取）
- 实际派发逻辑委托给 `dispatchCustomEventWeb`

**导入路径区分**：
```typescript
// Node.js（推荐，支持自动上下文）
import { dispatchCustomEvent } from "@langchain/core/callbacks/dispatch";

// 浏览器（必须显式传 config）
import { dispatchCustomEvent } from "@langchain/core/callbacks/dispatch/web";
```

## 与其他文件的关系

- **依赖**：
  - `./web.ts` — 实际派发逻辑
  - `../../runnables/config.js` — `RunnableConfig`, `ensureConfig`
  - `../../singletons/index.js` — `AsyncLocalStorageProviderSingleton`
- **Node.js 专用**：使用 `node:async_hooks`，不适用于浏览器/Edge Runtime
