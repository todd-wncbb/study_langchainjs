# env.ts — 运行时环境检测与环境变量读取

## 概述

`utils/env.ts` 提供了一套跨平台的运行时环境检测工具，以及统一的环境变量读取接口。由于 LangChain.js 需要在 Node.js、Deno、浏览器、Web Worker、Edge Runtime 等多种环境中运行，该模块屏蔽了各平台间的差异。

---

## 环境检测函数

### `isBrowser(): boolean`

```typescript
export const isBrowser = () =>
  typeof window !== "undefined" && typeof window.document !== "undefined";
```

检测是否在浏览器环境中运行（有 `window.document`）。

### `isWebWorker(): boolean`

```typescript
export const isWebWorker = () =>
  typeof globalThis === "object" &&
  globalThis.constructor &&
  globalThis.constructor.name === "DedicatedWorkerGlobalScope";
```

检测是否在 Web Worker 中运行（没有 `window`，但有特定的 `globalThis`）。

### `isJsDom(): boolean`

```typescript
export const isJsDom = () =>
  (typeof window !== "undefined" && window.name === "nodejs") ||
  (typeof navigator !== "undefined" && navigator.userAgent.includes("jsdom"));
```

检测是否在 jsdom（Node.js 中模拟浏览器的库，常用于测试）中运行。

### `isDeno(): boolean`

```typescript
export const isDeno = () => typeof Deno !== "undefined";
```

检测是否在 Deno 运行时中。注意：Supabase Edge Function 也提供 `Deno` 全局对象，但没有 `version` 属性，此函数也会返回 `true`。

### `isNode(): boolean`

```typescript
export const isNode = () =>
  typeof process !== "undefined" &&
  typeof process.versions !== "undefined" &&
  typeof process.versions.node !== "undefined" &&
  !isDeno();
```

检测是否在 Node.js 中运行。特别排除了 Deno 环境（Deno 也有 `process` 对象）。

---

## 环境名称获取

### `getEnv(): string`

```typescript
export const getEnv = () => {
  let env: string;
  if (isBrowser()) {
    env = "browser";
  } else if (isNode()) {
    env = "node";
  } else if (isWebWorker()) {
    env = "webworker";
  } else if (isJsDom()) {
    env = "jsdom";
  } else if (isDeno()) {
    env = "deno";
  } else {
    env = "other";
  }
  return env;
};
```

返回当前运行环境的字符串标识，可能的值：`"browser"` / `"node"` / `"webworker"` / `"jsdom"` / `"deno"` / `"other"`。

---

## 运行时环境信息

### `RuntimeEnvironment` 类型

```typescript
export type RuntimeEnvironment = {
  library: string;        // 固定为 "langchain-js"
  libraryVersion?: string;
  runtime: string;        // 对应 getEnv() 的返回值
  runtimeVersion?: string;
};
```

### `getRuntimeEnvironment(): RuntimeEnvironment`

```typescript
export function getRuntimeEnvironment(): RuntimeEnvironment {
  if (runtimeEnvironment === undefined) {
    const env = getEnv();
    runtimeEnvironment = {
      library: "langchain-js",
      runtime: env,
    };
  }
  return runtimeEnvironment;
}
```

返回缓存的运行时环境信息（只初始化一次，之后复用）。用于在追踪系统中标注运行环境。

---

## 环境变量读取

### `getEnvironmentVariable(name: string): string | undefined`

```typescript
export function getEnvironmentVariable(name: string): string | undefined {
  try {
    if (typeof process !== "undefined") {
      return process.env?.[name];
    } else if (isDeno()) {
      return Deno?.env.get(name);
    } else {
      return undefined;
    }
  } catch {
    return undefined;
  }
}
```

**关键设计**：

- 优先检查 `process.env`（Node.js 标准方式）
- 退而检查 `Deno.env.get()`（Deno 方式）
- 在浏览器中，环境变量不可用，返回 `undefined`
- 整体包裹 `try-catch`：某些 Deno 配置下访问环境变量会抛出权限错误（见 [issue #1412](https://github.com/langchain-ai/langchainjs/issues/1412)），捕获后静默返回 `undefined`

---

## 全局类型声明

```typescript
declare global {
  const Deno: { version: { deno: string }; env: { get: (name: string) => string | undefined; } } | undefined;
}
```

为 `Deno` 全局对象添加类型声明，避免 TypeScript 编译错误。

---

## 设计思路

该模块的核心目标是**零配置的跨平台兼容**。使用者不需要了解当前在哪个平台运行，直接调用 `getEnvironmentVariable("MY_API_KEY")` 即可在所有支持的平台上正确工作。

模块级变量 `runtimeEnvironment` 实现了懒初始化缓存，避免重复执行环境检测。

---

## 与其他文件的关系

- **`utils/callbacks.ts`**：用 `getEnvironmentVariable` 检测 LangSmith 追踪开关。
- **`utils/tiktoken.ts`**：间接依赖（通过 `async_caller.ts`）。
- **`load/index.ts`**：用 `getEnvironmentVariable` 从环境变量读取密钥（secrets）。
- **`singletons/tracer.ts`**：用 `getEnvironmentVariable` 读取 LangChain 回调配置。
- 几乎所有需要读取环境变量的模块都通过此文件而非直接访问 `process.env`。
