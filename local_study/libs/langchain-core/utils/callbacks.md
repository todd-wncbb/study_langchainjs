# callbacks.ts — 回调追踪开关检测

## 概述

`utils/callbacks.ts` 是一个极简的工具模块，仅包含一个函数：`isTracingEnabled`。该函数用于判断当前是否启用了 LangSmith 追踪（Tracing）功能。

---

## 核心函数

### `isTracingEnabled(tracingEnabled?: boolean): boolean`

```typescript
export const isTracingEnabled = (tracingEnabled?: boolean): boolean => {
  if (tracingEnabled !== undefined) {
    return tracingEnabled;
  }
  const envVars = [
    "LANGSMITH_TRACING_V2",
    "LANGCHAIN_TRACING_V2",
    "LANGSMITH_TRACING",
    "LANGCHAIN_TRACING",
  ];
  return !!envVars.find((envVar) => getEnvironmentVariable(envVar) === "true");
};
```

**参数**：
- `tracingEnabled`（可选）：如果显式传入，直接返回该值，优先级最高。

**返回值**：`true` 表示追踪已启用，`false` 表示未启用。

**检测逻辑**：

当未显式传入参数时，函数检查以下四个环境变量（按顺序，找到第一个值为 `"true"` 的即返回 `true`）：
1. `LANGSMITH_TRACING_V2` — LangSmith 新版追踪开关
2. `LANGCHAIN_TRACING_V2` — LangChain 旧版 V2 追踪开关（向后兼容）
3. `LANGSMITH_TRACING` — LangSmith 追踪开关
4. `LANGCHAIN_TRACING` — LangChain 早期追踪开关（向后兼容）

---

## 设计思路

该函数采用**显式参数优先**策略：调用方可以通过代码显式控制追踪状态，也可以通过环境变量进行全局配置。这种设计方便在测试环境中强制关闭追踪，或在特定请求中覆盖全局设置。

多个环境变量的兼容是历史遗留：LangSmith 最初叫 LangChain Plus，变量名也经历了多次迭代，为了保持向后兼容，所有旧变量名仍然有效。

---

## 与其他文件的关系

- **`utils/env.ts`**：依赖 `getEnvironmentVariable` 函数来读取环境变量，屏蔽了 Node.js / Deno / 浏览器环境差异。
- **`callbacks/manager.ts`**（间接）：Callback 管理器使用此函数决定是否启动 LangSmith tracer。
- **`singletons/tracer.ts`**（间接）：LangSmith 客户端初始化逻辑也依赖环境变量检测。
