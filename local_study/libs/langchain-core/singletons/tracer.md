# singletons/tracer.ts — LangSmith 客户端单例

## 概述

`singletons/tracer.ts` 管理 LangSmith 追踪客户端（`langsmith.Client`）的全局单例，确保整个应用生命周期内只创建一个客户端实例。

---

## 函数：`getDefaultLangChainClientSingleton()`

```typescript
let client: Client;

export const getDefaultLangChainClientSingleton = () => {
  if (client === undefined) {
    const clientParams =
      getEnvironmentVariable("LANGCHAIN_CALLBACKS_BACKGROUND") === "false"
        ? { blockOnRootRunFinalization: true }
        : {};
    client = new Client(clientParams);
  }
  return client;
};
```

**懒初始化**：首次调用时创建 `Client` 实例，后续调用返回同一实例。

**`LANGCHAIN_CALLBACKS_BACKGROUND` 环境变量**：
- 默认（未设置或 `"true"`）：LangSmith 使用自身的后台批量发送系统（非阻塞）。
- `"false"`：设置 `blockOnRootRunFinalization: true`，在根 Run 结束时等待所有追踪数据发送完成（阻塞）。这在 serverless 环境中有用，防止函数退出前追踪数据丢失。

---

## 函数：`setDefaultLangChainClientSingleton(newClient)`

```typescript
export const setDefaultLangChainClientSingleton = (newClient: Client) => {
  client = newClient;
};
```

允许替换全局客户端实例，主要用于测试（注入 mock 客户端）或需要自定义客户端配置的场景。

---

## 设计思路

单例模式确保所有追踪数据通过同一个客户端发送，避免创建多个独立的网络连接和批量队列。LangSmith 客户端内部维护了一个批量发送队列，多个实例会导致数据分散在不同队列中，降低批量效率。

---

## 与其他文件的关系

- **`singletons/callbacks.ts`**：`awaitAllCallbacks()` 调用 `getDefaultLangChainClientSingleton().awaitPendingTraceBatches()` 等待所有追踪批次发送。
- **`tracers/tracer_langchain.ts`**（间接）：LangChain Tracer 通过此单例获取 LangSmith 客户端。
