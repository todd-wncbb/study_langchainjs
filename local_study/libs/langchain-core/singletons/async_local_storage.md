# singletons/async_local_storage/index.ts — AsyncLocalStorage 提供者

## 概述

`singletons/async_local_storage/index.ts` 是 `AsyncLocalStorageProvider` 的主要实现文件，提供了 LangChain 上下文传播系统的核心类。这套系统基于 Node.js 的 `AsyncLocalStorage`（或其他平台的等效实现），在异步调用链中自动传递 Runnable 配置和上下文变量。

---

## `MockAsyncLocalStorage` 类

```typescript
export class MockAsyncLocalStorage implements AsyncLocalStorageInterface {
  getStore(): any { return undefined; }
  run<T>(_store: any, callback: () => T): T { return callback(); }
  enterWith(_store: any) { return undefined; }
}
```

不支持 AsyncLocalStorage 的环境（如浏览器）使用的 fallback 实现：
- `getStore()` 永远返回 `undefined`（无状态）
- `run()` 直接执行回调（不创建新上下文）
- `enterWith()` 什么都不做

---

## `AsyncLocalStorageProvider` 类（内部）

核心实现类，作为单例（`AsyncLocalStorageProviderSingleton`）使用。

### `getInstance(): AsyncLocalStorageInterface`

```typescript
getInstance(): AsyncLocalStorageInterface {
  return getGlobalAsyncLocalStorageInstance() ?? mockAsyncLocalStorage;
}
```

优先返回全局注册的真实 AsyncLocalStorage 实例；如果未注册，返回 mock 实现。

### `getRunnableConfig()`

```typescript
getRunnableConfig() {
  const storage = this.getInstance();
  return storage.getStore()?.extra?.[LC_CHILD_KEY];
}
```

从当前 AsyncLocalStorage store 中读取 Runnable 配置。`LC_CHILD_KEY` 是 `Symbol.for("lc:child_config")`，存储在 RunTree 的 `extra` 属性中。

---

### `runWithConfig<T>(config, callback, avoidCreatingRootRunTree?): T`

**这是整个上下文传播系统最核心的方法。**

```typescript
runWithConfig<T>(
  config: any,
  callback: () => T,
  avoidCreatingRootRunTree?: boolean
): T
```

在给定配置下运行 `callback`，并在 AsyncLocalStorage 中设置相应的追踪上下文：

**工作流程**：

1. **配置 CallbackManager**：
   ```typescript
   const callbackManager = CallbackManager._configureSync(
     config?.callbacks, undefined, config?.tags, undefined, config?.metadata
   );
   ```

2. **查找或创建 RunTree**：
   - 如果存在 `LangChainTracer`（追踪已启用）且有 `parentRunId`，从 tracer 获取已有 RunTree
   - 否则（`avoidCreatingRootRunTree` 为 false），创建一个 `tracingEnabled: false` 的根 RunTree（作为上下文容器，不实际发送追踪）

3. **将配置存入 RunTree**：
   ```typescript
   runTree.extra = { ...runTree.extra, [LC_CHILD_KEY]: config };
   ```

4. **传播上下文变量**：
   ```typescript
   if (previousValue?.[_CONTEXT_VARIABLES_KEY] !== undefined) {
     runTree[_CONTEXT_VARIABLES_KEY] = previousValue[_CONTEXT_VARIABLES_KEY];
   }
   ```
   如果父上下文有上下文变量，继承到新的 RunTree 中。

5. **在新上下文中运行**：
   ```typescript
   return storage.run(runTree, callback);
   ```
   `storage.run` 确保 `callback` 内部（包括所有异步操作的回调）调用 `storage.getStore()` 时返回的是这个 `runTree`。

### `initializeGlobalInstance(instance)`

```typescript
initializeGlobalInstance(instance: AsyncLocalStorageInterface) {
  if (getGlobalAsyncLocalStorageInstance() === undefined) {
    setGlobalAsyncLocalStorageInstance(instance);
  }
}
```

只在全局实例未初始化时设置，防止重复初始化覆盖已有状态。

---

## AsyncLocalStorage 如何传播 context

`AsyncLocalStorage` 是 Node.js 的异步上下文管理机制，类似于其他语言的线程局部存储（thread-local storage），但适用于异步场景：

```
runWithConfig(config, async () => {
  // 在这里，storage.getStore() 返回包含 config 的 runTree
  
  await someAsyncOperation();
  // ↑ 即使经过多个 await 点，上下文依然保持
  
  await anotherAsyncCall();
  // ↑ 甚至传递给子 Promise / setTimeout，上下文也是对的
});
```

**关键原理**：Node.js 的 `AsyncLocalStorage.run(store, callback)` 会将 `store` 与当前异步资源（async resource）绑定。当 `callback` 内部的任何异步操作（`setTimeout`、`Promise`、IO 回调等）被调度时，它们自动继承父资源的 store。

这使得以下代码能够工作：
```typescript
// Runnable A 设置配置
AsyncLocalStorageProviderSingleton.runWithConfig(config, async () => {
  // Runnable B 嵌套调用，自动继承配置
  await runnableB.invoke(input);
  // runnableB 内部通过 getRunnableConfig() 可以获取到 config
});
```

---

## 与其他文件的关系

- **`singletons/async_local_storage/globals.ts`**：全局 AsyncLocalStorage 实例的存取接口。
- **`singletons/async_local_storage/context.ts`**：`setContextVariable`/`getContextVariable` 使用 `_CONTEXT_VARIABLES_KEY` 操作上下文变量。
- **`context.ts`**（根级）：在导入时调用 `initializeGlobalInstance(new AsyncLocalStorage())`，初始化 Node.js 实现。
- **`utils/stream.ts`**：`AsyncGeneratorWithSetup.next()` 包裹在 `runWithConfig` 中，确保流迭代时上下文正确传播。
