# config.ts — 配置管理工具函数

**文件路径**: `libs/langchain-core/src/runnables/config.ts`

## 概述

该文件提供了一系列工具函数，用于创建、合并、修补（patch）和提取 `RunnableConfig` 配置对象。这些函数在整个 Runnables 系统中被频繁调用，是配置传递机制的核心。

---

## 常量

```typescript
export const DEFAULT_RECURSION_LIMIT = 25;
```

默认递归深度限制。`RunnableLambda` 在每次递归调用时会将此值减 1，到达 0 时抛出错误。

---

## 函数详解

### `_getTracingInheritableMetadataFromConfig`

```typescript
export function _getTracingInheritableMetadataFromConfig(
  config: RunnableConfig
): Record<string, unknown> | undefined
```

从配置的 `configurable` 字段中提取可继承给 LangSmith 追踪系统的元数据。

**过滤规则**：
- 排除以 `__` 开头的私有键
- 排除已在 `metadata` 中存在的键（避免重复）
- 排除 `api_key` 等敏感键（由 `CONFIGURABLE_TO_TRACING_METADATA_EXCLUDED_KEYS` 集合定义）
- 只传递 `string`、`number`、`boolean` 类型的原始值（避免复杂对象被序列化为追踪数据）

---

### `getCallbackManagerForConfig`

```typescript
export async function getCallbackManagerForConfig(
  config?: RunnableConfig
): Promise<CallbackManager | undefined>
```

根据配置创建（或获取）一个 `CallbackManager` 实例。这是每次调用链开始时的第一步，用于建立回调系统（用于 LangSmith 追踪、流式日志等）。

内部调用 `CallbackManager._configureSync`，将 `config.callbacks`、`config.tags`、`config.metadata` 等整合进去，同时注入从 `configurable` 中提取的可继承元数据。

---

### `mergeConfigs`

```typescript
export function mergeConfigs<CallOptions extends RunnableConfig>(
  ...configs: (CallOptions | RunnableConfig | undefined | null)[]
): Partial<CallOptions>
```

将多个配置对象合并为一个。这是**深合并**而非简单覆盖，不同字段有各自的合并策略：

| 字段 | 合并策略 |
|------|----------|
| `metadata` | 对象展开合并（`{ ...base, ...override }`），后者覆盖同名键 |
| `tags` | 数组去重合并（使用 `Set`），避免重复标签 |
| `configurable` | 对象展开合并 |
| `timeout` | 取两者**最小值**（更严格的超时获胜） |
| `signal` | 使用 `AbortSignal.any()`（任意一个中止则中止），若浏览器不支持则使用后者 |
| `callbacks` | 六种情况（数组/管理器 × 基础/覆盖）分别处理，最终合并所有 handler |
| 其他字段 | 后者覆盖前者（`override ?? base`） |

**使用场景示例**：
```typescript
// RunnableBinding 合并绑定配置与调用时配置
const mergedConfig = mergeConfigs(this.config, callOptions, this.kwargs);
```

---

### `ensureConfig`

```typescript
export function ensureConfig<CallOptions extends RunnableConfig>(
  config?: CallOptions
): CallOptions
```

**最重要的工具函数之一**。确保配置对象包含所有必要的默认值，并进行标准化处理。

#### 执行流程

1. **读取隐式配置**：从 `AsyncLocalStorageProviderSingleton` 获取通过异步本地存储隐式传递的配置（LangGraph 中广泛使用），排除 `runId` 和 `runName` 防止子 run 误继承父 run 的 ID。

2. **填充默认值**：
   ```typescript
   let empty: RunnableConfig = {
     tags: [],
     metadata: {},
     recursionLimit: 25,
     runId: undefined,
   };
   ```

3. **模型名称同步**：若 `configurable.model` 是字符串，自动将其同步到 `metadata.model`，方便 LangSmith 追踪展示模型信息。

4. **超时处理**（关键逻辑）：
   - 将数值型 `timeout` 转换为 `AbortSignal.timeout(ms)`
   - 将原始毫秒数保存到 `metadata.timeoutMs`（供下游 SDK 使用）
   - 若已有 `signal`，使用 `AbortSignal.any()` 组合二者
   - **删除 `timeout` 字段**（重要！防止重复规范化导致超时累加）

#### 为什么删除 `timeout`？

注释中详细解释了这一设计决策：
- **幂等性**：`ensureConfig` 在调用栈中可能被多次调用，保留 `timeout` 会导致每次都生成新的 signal 并组合
- **单一执行路径**：所有取消逻辑统一通过 `signal` 处理
- **防止子 Runnable 重复累加超时**：`pickRunnableConfigKeys` 传递配置时会保留 `timeout`，删除后避免子调用重新计算

---

### `patchConfig`

```typescript
export function patchConfig<CallOptions extends RunnableConfig>(
  config: Partial<CallOptions> = {},
  {
    callbacks,
    maxConcurrency,
    recursionLimit,
    runName,
    configurable,
    runId,
  }: RunnableConfig = {}
): Partial<CallOptions>
```

在已有配置基础上修补特定字段，常用于为子调用注入新的 `callbacks`（子 run manager）。

**特殊行为**：
- 替换 `callbacks` 时会同时删除 `runName`（`runName` 只对当前 run 有效，不应传递给子 run）
- 提供 `runId` 时会**删除**原有的 `runId`（避免子 run 继承父 run ID）

**典型用法**：
```typescript
// 在 RunnableSequence 中为每个步骤创建子回调管理器
patchConfig(config, {
  callbacks: runManager?.getChild(`seq:step:${i + 1}`),
})
```

---

### `pickRunnableConfigKeys`

```typescript
export function pickRunnableConfigKeys<CallOptions extends Record<string, any>>(
  config?: CallOptions
): Partial<RunnableConfig> | undefined
```

从任意配置对象中只提取 `RunnableConfig` 相关的字段，丢弃特定 Runnable 的私有选项（如 `temperature`、`model` 等模型参数）。

提取的字段：`configurable`、`recursionLimit`、`callbacks`、`tags`、`metadata`、`maxConcurrency`、`timeout`、`signal`，以及 LangGraph 专用的 `store`。

**用途**：传递给 `AsyncLocalStorageProviderSingleton.runWithConfig()`，在异步上下文中传播配置，同时避免泄露不相关的字段。

---

## 设计模式

### 配置流动模型

```
用户调用 invoke(input, userConfig)
    ↓
ensureConfig(userConfig)         ← 填充默认值，处理 timeout
    ↓
getCallbackManagerForConfig()    ← 初始化回调系统
    ↓
子 Runnable 调用时:
patchConfig(config, { callbacks: runManager.getChild() })
    ↓
子 Runnable 内部再次调用 ensureConfig()  ← 幂等
```

### AsyncLocalStorage 隐式配置传播

LangGraph 通过 `AsyncLocalStorageProviderSingleton` 将配置隐式注入到调用栈中的所有 Runnable，而无需显式传参。`ensureConfig` 在每次调用时读取这个隐式配置，实现配置的自动传播。
