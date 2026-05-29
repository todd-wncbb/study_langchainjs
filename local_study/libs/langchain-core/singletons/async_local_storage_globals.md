# singletons/async_local_storage/globals.ts — 全局 AsyncLocalStorage 存取

## 概述

`singletons/async_local_storage/globals.ts` 是整个异步上下文系统的底层基础，定义了 `AsyncLocalStorageInterface` 接口，以及在 `globalThis` 上存取全局 AsyncLocalStorage 实例的函数。

---

## `AsyncLocalStorageInterface` 接口

```typescript
export interface AsyncLocalStorageInterface {
  getStore: () => any | undefined;
  run: <T>(store: any, callback: () => T) => T;
  enterWith: (store: any) => void;
}
```

抽象接口，对应 Node.js `AsyncLocalStorage` 的三个核心方法：

| 方法 | 说明 |
|------|------|
| `getStore()` | 获取当前异步上下文中存储的数据 |
| `run(store, callback)` | 在新的异步上下文中执行 callback，该上下文的 store 为 `store` |
| `enterWith(store)` | 修改当前上下文的 store（影响当前及之后的代码） |

---

## 常量定义

### `TRACING_ALS_KEY`

```typescript
export const TRACING_ALS_KEY = Symbol.for("ls:tracing_async_local_storage");
```

在 `globalThis` 上存储 AsyncLocalStorage 实例的 Symbol 键。使用 `Symbol.for`（全局注册）而非 `Symbol()`（本地创建），确保即使有多个 `@langchain/core` 实例（不同版本），它们也能访问到同一个全局实例。

### `_CONTEXT_VARIABLES_KEY`

```typescript
export const _CONTEXT_VARIABLES_KEY = Symbol.for("lc:context_variables");
```

在 AsyncLocalStorage store（RunTree 对象）中存储上下文变量的特殊属性键。同样使用 `Symbol.for` 确保跨包兼容。

---

## 函数：`setGlobalAsyncLocalStorageInstance`

```typescript
export const setGlobalAsyncLocalStorageInstance = (
  instance: AsyncLocalStorageInterface
) => {
  (globalThis as any)[TRACING_ALS_KEY] = instance;
};
```

将 AsyncLocalStorage 实例注册到全局对象（`globalThis`），使所有包都能访问同一实例。

---

## 函数：`getGlobalAsyncLocalStorageInstance`

```typescript
export const getGlobalAsyncLocalStorageInstance = ():
  | AsyncLocalStorageInterface
  | undefined => {
  return (globalThis as any)[TRACING_ALS_KEY];
};
```

从全局对象读取 AsyncLocalStorage 实例。未初始化时返回 `undefined`。

---

## 为什么用 `globalThis` 而不是模块变量？

如果用模块变量（`let instance = ...`），当同一个 Node.js 进程中加载了多个版本的 `@langchain/core`（常见于大型项目），每个版本会有自己的变量，导致上下文无法跨版本传播。

通过 `globalThis[Symbol.for("...")]`，所有版本共享同一个实例，解决了版本隔离问题。`Symbol.for` 确保使用相同字符串的 Symbol 在全局是同一个对象。

---

## 与其他文件的关系

- **`singletons/async_local_storage/index.ts`**：`AsyncLocalStorageProvider` 调用这些函数管理全局实例。
- **`singletons/callbacks.ts`**：直接调用 `getGlobalAsyncLocalStorageInstance()`（注释说明：为避免循环依赖，不使用上层单例）。
- **`context.ts`**（根级）：通过 `AsyncLocalStorageProviderSingleton.initializeGlobalInstance(new AsyncLocalStorage())` 间接调用 `setGlobalAsyncLocalStorageInstance`。
