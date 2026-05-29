# callbacks/promises.ts 代码解释

## 概述

`promises.ts` 是一个极简的重新导出文件，将 `singletons/callbacks.js` 中的 `awaitAllCallbacks` 和 `consumeCallback` 函数暴露到 `callbacks` 模块命名空间下。

## 文件内容

```typescript
import { awaitAllCallbacks, consumeCallback } from "../singletons/callbacks.js";

export { awaitAllCallbacks, consumeCallback };
```

## 导出函数说明

### `consumeCallback(callback, wait?)`

控制单个回调处理器的执行模式：
- `wait=true`（同步模式）：`await callback()`，等待完成后继续
- `wait=false`（后台模式）：将 Promise 存入全局队列，立即返回，不阻塞调用者

这是整个 LangChain 回调系统异步/同步模式切换的关键函数。每当 `CallbackManager` 广播事件时，都通过 `consumeCallback(async () => { handler.handleXxx(...) }, handler.awaitHandlers)` 来控制是否等待处理器完成。

```typescript
// 在 manager.ts 中的典型用法
await Promise.all(
  this.handlers.map((handler) =>
    consumeCallback(async () => {
      await handler.handleLLMEnd?.(output, this.runId, ...);
    }, handler.awaitHandlers)
  )
);
```

### `awaitAllCallbacks()`

等待所有**后台**回调任务完成。在程序退出前调用，确保所有异步处理器（如 LangSmith 上传）都已完成。

```typescript
// 典型用法：在测试结束或应用关闭时
await awaitAllCallbacks();
```

## 设计意图

### 为什么有这个间接层

实际实现在 `../singletons/callbacks.js` 中，而非直接在 `callbacks/` 目录下。这种分层设计的原因：

1. **全局单例**：后台 Promise 队列必须是全局状态，通过 `singletons/` 管理确保唯一性
2. **循环依赖避免**：`callbacks/manager.ts` 不直接依赖 `singletons/callbacks.ts` 的全部内容
3. **职责分离**：`callbacks/` 目录专注于接口定义，底层实现细节放在 `singletons/`

### 后台回调的工作机制

```typescript
// singletons/callbacks.ts（简化示意）
const callbackQueue: Promise<void>[] = [];

export function consumeCallback(callback: () => Promise<void>, wait: boolean) {
  if (wait) {
    return callback();  // 同步等待
  } else {
    const promise = callback();
    callbackQueue.push(promise);  // 加入后台队列
    return Promise.resolve();    // 立即返回
  }
}

export async function awaitAllCallbacks() {
  await Promise.all(callbackQueue);
  callbackQueue.length = 0;
}
```

## 对后台处理器的影响

当 `handler.awaitHandlers = false` 时：
- 事件广播不阻塞 LLM/Chain 的主流程
- 适合日志记录、监控等"旁路"处理器
- 程序结束前需要调用 `awaitAllCallbacks()` 确保处理完成

当 `handler.awaitHandlers = true` 时（`raiseError = true` 时自动设置）：
- 每个事件必须等处理器完成后才能继续
- 处理器错误会冒泡到调用方
- 适合需要严格保证执行顺序的场景

## 环境变量控制

`LANGCHAIN_CALLBACKS_BACKGROUND=false` 时，所有处理器默认 `awaitHandlers=true`，即所有回调变为同步等待模式。这在调试时非常有用：

```bash
LANGCHAIN_CALLBACKS_BACKGROUND=false node my-app.js
```

## 与其他文件的关系

- **来源**：`../singletons/callbacks.js`（实际实现）
- **被使用**：`manager.ts` 中每次广播事件都调用 `consumeCallback`
- **用户侧**：在需要确保所有监控/日志完成时调用 `awaitAllCallbacks`
