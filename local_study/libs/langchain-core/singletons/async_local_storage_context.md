# singletons/async_local_storage/context.ts — 上下文变量 API

## 概述

`singletons/async_local_storage/context.ts` 实现了 LangChain 的上下文变量系统：`setContextVariable` / `getContextVariable`。这套 API 允许在当前 Runnable 及其所有子 Runnable 中共享任意数据，类似于 React 的 Context API。

---

## 函数：`setContextVariable<T>(name, value)`

```typescript
export function setContextVariable<T>(name: PropertyKey, value: T): void
```

设置上下文变量，对当前 Runnable 及其子 Runnable 可见。

**实现逻辑**：

```typescript
const asyncLocalStorageInstance = getGlobalAsyncLocalStorageInstance();
const runTree = asyncLocalStorageInstance.getStore();

// 1. 复制现有上下文变量（不可变更新）
const contextVars = { ...runTree?.[_CONTEXT_VARIABLES_KEY] };
contextVars[name] = value;

// 2. 创建新的 store（可能是 RunTree 的副本，或普通对象）
let newValue = {};
if (isRunTree(runTree)) {
  newValue = new RunTree(runTree);  // 保留追踪配置
}
newValue[_CONTEXT_VARIABLES_KEY] = contextVars;

// 3. 用 enterWith 替换当前上下文
asyncLocalStorageInstance.enterWith(newValue);
```

**`enterWith` vs `run` 的区别**：
- `run(store, callback)`：只在 callback 内部使用新 store，callback 外不受影响
- `enterWith(store)`：从此刻起（包括调用方及其父 context）都使用新 store

`setContextVariable` 使用 `enterWith` 是因为它需要修改**当前**上下文，而不是创建新的子上下文。

**父子隔离**：子 Runnable 中的 `setContextVariable` 调用不会影响父 Runnable：
- `runWithConfig` 使用 `storage.run(runTree, callback)` 为子 Runnable 创建了独立的上下文作用域
- 子 Runnable 的 `enterWith` 只影响该作用域内的 store
- 父 Runnable 退出 `run` 后，上下文恢复到之前的值

---

## 函数：`getContextVariable<T>(name)`

```typescript
export function getContextVariable<T = any>(name: PropertyKey): T | undefined
```

获取上下文变量的值。

```typescript
const asyncLocalStorageInstance = getGlobalAsyncLocalStorageInstance();
if (asyncLocalStorageInstance === undefined) {
  return undefined;  // 未初始化时静默返回
}
const runTree = asyncLocalStorageInstance.getStore();
return runTree?.[_CONTEXT_VARIABLES_KEY]?.[name];
```

---

## 使用示例

```typescript
import { RunnableLambda } from "@langchain/core/runnables";
import { getContextVariable, setContextVariable } from "@langchain/core/context";

const nested = RunnableLambda.from(() => {
  console.log(getContextVariable("foo")); // "bar"（继承自父）
  setContextVariable("foo", "baz");        // 覆盖，但只影响子
  return getContextVariable("foo");         // "baz"
});

const runnable = RunnableLambda.from(async () => {
  setContextVariable("foo", "bar");
  const res = await nested.invoke({});
  console.log(getContextVariable("foo")); // 仍是 "bar"（子修改不影响父）
  return res;
});

console.log(getContextVariable("foo")); // undefined（尚未设置）
const result = await runnable.invoke({});
// result === "baz"
```

---

## `registerConfigureHook` 函数

```typescript
export const registerConfigureHook = (config: ConfigureHook) => {
  if (config.envVar && !config.handlerClass) {
    throw new Error("If envVar is set, handlerClass must also be set.");
  }
  setContextVariable(LC_CONFIGURE_HOOKS_KEY, [..._getConfigureHooks(), config]);
};
```

注册一个配置钩子，用于自动向所有 run 添加 callback handler：

```typescript
type ConfigureHook = {
  contextVar?: string;       // 存储 handler 实例的上下文变量名
  inheritable?: boolean;     // 子 run 是否继承
  handlerClass?: new (...) => BaseCallbackHandler; // handler 类
  envVar?: string;           // 控制激活的环境变量名
};
```

**两种使用方式**：
1. **上下文变量方式**：通过 `setContextVariable` 存储 handler，通过 `contextVar` 查找
2. **环境变量方式**：检测 `envVar` 是否为 `"true"`，是则实例化 `handlerClass`

---

## 与其他文件的关系

- **`singletons/async_local_storage/globals.ts`**：提供 `getGlobalAsyncLocalStorageInstance`、`_CONTEXT_VARIABLES_KEY`。
- **`context.ts`**（根级）：重导出这些函数作为公共 API。
- **`callbacks/manager.ts`**（间接）：`_getConfigureHooks` 在配置 callback manager 时被调用。
