# singletons/index.ts — 单例模块索引

## 概述

`singletons/index.ts` 是 singletons 模块的对外入口，重导出核心单例类和关键常量。

---

## 内容

```typescript
import {
  type AsyncLocalStorageInterface,
  AsyncLocalStorageProviderSingleton,
  MockAsyncLocalStorage,
} from "./async_local_storage/index.js";
import { _CONTEXT_VARIABLES_KEY } from "./async_local_storage/globals.js";

export {
  type AsyncLocalStorageInterface,
  AsyncLocalStorageProviderSingleton,
  MockAsyncLocalStorage,
};
export { _CONTEXT_VARIABLES_KEY };
```

---

## 导出内容

### `AsyncLocalStorageProviderSingleton`

最核心的单例对象，是整个 LangChain 异步上下文传播系统的入口点。提供：
- `getInstance()`：获取当前 AsyncLocalStorage 实现（真实或 mock）
- `getRunnableConfig()`：获取当前 Runnable 配置
- `runWithConfig(config, callback)`：在特定配置下运行回调
- `initializeGlobalInstance(instance)`：初始化全局 AsyncLocalStorage 实例

### `AsyncLocalStorageInterface`

AsyncLocalStorage 的抽象接口，允许替换底层实现。

### `MockAsyncLocalStorage`

不实际存储任何内容的 mock 实现，用于不支持 AsyncLocalStorage 的环境（浏览器等）或测试。

### `_CONTEXT_VARIABLES_KEY`

`Symbol.for("lc:context_variables")`，用于在 AsyncLocalStorage 的 store 对象中存储上下文变量的特殊键。

---

## 与其他文件的关系

- **`utils/stream.ts`**：`AsyncGeneratorWithSetup` 使用 `AsyncLocalStorageProviderSingleton.runWithConfig` 传播上下文。
- **`context.ts`**（根级）：`initializeGlobalInstance` 在此文件中被调用，初始化 Node.js `AsyncLocalStorage`。
- **`singletons/callbacks.ts`**：`consumeCallback` 直接调用 `getGlobalAsyncLocalStorageInstance`（避免循环依赖）。
