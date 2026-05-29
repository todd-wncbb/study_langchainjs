# types.ts — Runnable 核心类型定义

**文件路径**: `libs/langchain-core/src/runnables/types.ts`

## 概述

该文件定义了整个 Runnables 系统的基础类型接口，是所有可运行单元（Runnable）的类型契约。所有可运行组件都必须实现 `RunnableInterface`，而 `RunnableConfig` 则是贯穿整个系统的配置传递载体。

---

## 类型详解

### `RunnableBatchOptions`

```typescript
export type RunnableBatchOptions = {
  /** @deprecated Pass in via the standard runnable config object instead */
  maxConcurrency?: number;
  returnExceptions?: boolean;
};
```

批量调用时的选项：
- `maxConcurrency`：最大并发数，**已废弃**，请通过 `RunnableConfig` 传递。
- `returnExceptions`：若为 `true`，批量调用中单个失败不会抛出异常，而是将错误对象混入结果数组。

---

### `RunnableIOSchema`

```typescript
export type RunnableIOSchema = {
  name?: string;
  schema: InteropZodType;
};
```

描述一个 Runnable 的输入/输出 schema（Zod 类型），用于图节点的 schema 声明。

---

### `RunnableInterface<RunInput, RunOutput, CallOptions>`

**核心接口**，所有 Runnable 实现必须满足此接口。泛型参数：
- `RunInput`：输入类型（默认 `any`）
- `RunOutput`：输出类型（默认 `any`）
- `CallOptions`：调用选项类型，必须继承 `RunnableConfig`

#### 方法一览

| 方法 | 说明 |
|------|------|
| `invoke(input, options?)` | 单次同步执行，返回 `Promise<RunOutput>` |
| `batch(inputs, options?, batchOptions?)` | 批量执行多个输入，有三个重载支持 `returnExceptions` |
| `stream(input, options?)` | 流式返回输出，返回可迭代的可读流 |
| `transform(generator, options)` | 将输入异步生成器转换为输出异步生成器（流式链传播核心） |
| `getName(suffix?)` | 获取 Runnable 的名称，用于追踪和调试 |

`batch` 方法有三个重载，用于精确区分是否接受异常作为返回值：
```typescript
// 不返回异常（默认）
batch(inputs, options?, { returnExceptions?: false }): Promise<RunOutput[]>
// 返回混合结果（含 Error）
batch(inputs, options?, { returnExceptions: true }): Promise<(RunOutput | Error)[]>
```

---

### `Edge`

```typescript
export interface Edge {
  source: string;
  target: string;
  data?: string;
  conditional?: boolean;
}
```

图结构中的有向边，表示两个节点之间的数据流方向。`conditional` 为 `true` 时表示条件边（虚线箭头）。

---

### `Node`

```typescript
export interface Node {
  id: string;
  name: string;
  data: RunnableIOSchema | RunnableInterface;
  metadata?: Record<string, any>;
}
```

图结构中的节点，`data` 可以是一个实际的 Runnable 实例，或者是一个 schema 描述（用于 Input/Output 占位节点）。

---

### `RunnableConfig<ConfigurableFieldType>`

**配置类型**，继承自 `BaseCallbackConfig`，在整个调用链中传递。

```typescript
export interface RunnableConfig<
  ConfigurableFieldType extends Record<string, any> = Record<string, any>
> extends BaseCallbackConfig {
  configurable?: ConfigurableFieldType;
  recursionLimit?: number;
  maxConcurrency?: number;
  timeout?: number;
  signal?: AbortSignal;
}
```

#### 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `configurable` | `Record<string, any>` | 运行时可配置字段（如模型名称、session ID 等），用于 `RunnableBinding` 动态配置 |
| `recursionLimit` | `number` | 最大递归深度，默认 25，防止无限递归 |
| `maxConcurrency` | `number` | 最大并发调用数 |
| `timeout` | `number` | 超时时间（毫秒），`ensureConfig` 会将其转换为 `AbortSignal` |
| `signal` | `AbortSignal` | 中止信号，可通过 `AbortController` 取消调用 |

#### 继承自 `BaseCallbackConfig` 的字段

- `callbacks`：回调处理器（数组或 `CallbackManager`）
- `tags`：标签，用于追踪过滤
- `metadata`：元数据，附加到运行记录
- `runName`：此次运行的名称

---

## 设计要点

1. **跨版本兼容**：`RunnableInterface` 注释中明确说明不应在补丁版本（patch releases）中修改，保证跨版本兼容性。

2. **泛型传递**：`CallOptions extends RunnableConfig` 允许子类扩展配置选项（如 `ChatOpenAI` 可能接受额外的 OpenAI 特定参数），同时保持与基础 `RunnableConfig` 的兼容性。

3. **`transform` 方法的重要性**：`transform` 是流式链传播的关键——它接受 `AsyncGenerator<RunInput>` 并输出 `AsyncGenerator<RunOutput>`，允许流式数据在整个链中逐块传递，无需缓冲全部输入。
