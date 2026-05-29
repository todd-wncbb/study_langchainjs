# context.ts（根级） — 上下文变量公共入口

## 概述

`context.ts`（根级文件，区别于 `utils/context.ts`）是上下文变量功能的**公共入口点**。它在导入时自动初始化 Node.js `AsyncLocalStorage`，使上下文变量功能开箱即用。

---

## 关键注释

```typescript
/* __LC_ALLOW_ENTRYPOINT_SIDE_EFFECTS__ */

/**
 * This file exists as a convenient public entrypoint for functionality
 * related to context variables.
 *
 * Because it automatically initializes AsyncLocalStorage, internal
 * functionality SHOULD NEVER import from this file outside of tests.
 */
```

**重要**：此文件有副作用（自动初始化 AsyncLocalStorage），框架**内部代码不应导入此文件**，以避免意外的初始化时序问题。只有最终用户代码（通过 `@langchain/core/context` 导入）才应使用此文件。

---

## 自动初始化

```typescript
import { AsyncLocalStorage } from "node:async_hooks";
import { AsyncLocalStorageProviderSingleton } from "./singletons/index.js";

AsyncLocalStorageProviderSingleton.initializeGlobalInstance(
  new AsyncLocalStorage()
);
```

当用户代码 `import { setContextVariable } from "@langchain/core/context"` 时，Node.js 的 `AsyncLocalStorage` 会自动初始化为全局 ALS 实例。

---

## 导出内容

```typescript
export {
  getContextVariable,
  setContextVariable,
  registerConfigureHook,
  type ConfigureHook,
};

export const foo = "bar";  // 历史遗留（用于测试），无实际意义
```

---

## 为什么需要单独的入口文件？

框架内部（`utils/stream.ts`、`runnables/base.ts` 等）也需要使用上下文功能（通过 `AsyncLocalStorageProviderSingleton`），但它们不应该触发 `new AsyncLocalStorage()` 的初始化——那应该由用户代码在适当时机控制。

通过将"初始化副作用"放在独立的入口文件中，框架可以在不触发初始化的情况下使用内部 API，而用户只需导入 `@langchain/core/context` 就能得到完整功能。

---

## 与其他文件的关系

- **`singletons/async_local_storage/index.ts`**：`initializeGlobalInstance` 的来源。
- **`singletons/async_local_storage/context.ts`**：`setContextVariable`、`getContextVariable` 的实现来源。
- **框架内部**（禁止导入）：内部代码通过 `singletons/index.ts` 使用 `AsyncLocalStorageProviderSingleton`，不触发初始化副作用。
