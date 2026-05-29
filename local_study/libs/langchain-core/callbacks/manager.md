# callbacks/manager.ts 代码解释

## 概述

`manager.ts` 是整个 callbacks 系统的核心管理文件，实现了 `CallbackManager` 及其配套的 `BaseRunManager` 系列类。`CallbackManager` 负责：

1. **聚合多个回调处理器**，在适当时机广播事件
2. **管理 run 的层级关系**（父 run → 子 run）
3. **控制处理器的继承性**（是否传播到子 run）
4. **自动配置** LangSmith 追踪、详细日志等全局设置

## 核心类型

### `Callbacks` 类型

```typescript
export type Callbacks =
  | CallbackManager
  | (BaseCallbackHandler | CallbackHandlerMethods)[];
```

回调的两种形式：
- 直接传入 `CallbackManager` 实例（包含完整配置）
- 传入处理器数组（会被包装进新的 `CallbackManager`）

### `BaseCallbackConfig`

```typescript
export interface BaseCallbackConfig {
  runName?: string;     // 此次 run 的名称
  tags?: string[];      // 标签（传播到子 run）
  metadata?: Record<string, unknown>;  // 元数据
  callbacks?: Callbacks;  // 回调处理器
  runId?: string;       // 指定 run ID（否则自动生成 UUID）
}
```

传递给每次链调用的基础配置接口。

### `parseCallbackConfigArg(arg)` 函数

```typescript
export function parseCallbackConfigArg(arg: Callbacks | BaseCallbackConfig | undefined)
  : BaseCallbackConfig
```

统一处理多种输入格式：
- `undefined` → 空配置 `{}`
- 数组（handlers）或有 `name` 属性的对象（CallbackManager）→ `{ callbacks: arg }`
- 已是 `BaseCallbackConfig` → 原样返回

## `BaseRunManager` 基类

```typescript
export class BaseRunManager {
  constructor(
    public readonly runId: string,
    public readonly handlers: BaseCallbackHandler[],    // 当前 run 的全部处理器
    protected readonly inheritableHandlers: BaseCallbackHandler[], // 传给子 run 的处理器
    protected readonly tags: string[],
    protected readonly inheritableTags: string[],
    protected readonly metadata: Record<string, unknown>,
    protected readonly inheritableMetadata: Record<string, unknown>,
    protected readonly _parentRunId?: string
  )
```

`BaseRunManager` 代表一个**正在执行的 run**（已经通过 `handleXxxStart` 创建），持有该 run 所有相关信息：
- 当前 run ID 和父 run ID
- 全部处理器列表
- 标签和元数据（区分"当前用"和"可继承用"）

**`handleText` 和 `handleCustomEvent` 方法**：BaseRunManager 内置的两个广播方法，通过 `consumeCallback` 向所有处理器广播文本/自定义事件。

## 专用 RunManager 类

每种 run 类型都有对应的 RunManager，封装了该类型 run 在执行期间可以触发的事件：

### `CallbackManagerForLLMRun`

可触发事件：
- `handleLLMNewToken` — 流式 token
- `handleChatModelStreamEvent` — ChatModel 流式事件
- `handleLLMError` — 错误
- `handleLLMEnd` — 结束

### `CallbackManagerForChainRun`

可触发事件：
- `handleChainError`, `handleChainEnd`
- `handleAgentAction`, `handleAgentEnd`
- `getChild()` — 创建子 CallbackManager

### `CallbackManagerForToolRun`

可触发事件：
- `handleToolError`, `handleToolEnd`
- `handleToolEvent` — 流式工具事件
- `getChild()` — 创建子 CallbackManager

### `CallbackManagerForRetrieverRun`

可触发事件：
- `handleRetrieverEnd`, `handleRetrieverError`
- `getChild()` — 创建子 CallbackManager

**`getChild(tag?)` 方法**（各 RunManager 均有）：

```typescript
getChild(tag?: string): CallbackManager {
  const manager = new CallbackManager(this.runId);  // 父 run ID 成为子 manager 的父 ID
  manager.setHandlers(this.inheritableHandlers);    // 只继承 inheritable 处理器
  manager.addTags(this.inheritableTags);
  manager.addMetadata(this.inheritableMetadata);
  if (tag) manager.addTags([tag], false);  // 添加非继承标签
  return manager;
}
```

通过 `getChild()` 创建的子 `CallbackManager` 建立了 run 的层级树结构：父 run ID 作为子 manager 的 `_parentRunId`。

## `CallbackManager` 核心类

### 属性

```typescript
export class CallbackManager extends BaseCallbackManager {
  handlers: BaseCallbackHandler[] = [];            // 全部处理器
  inheritableHandlers: BaseCallbackHandler[] = []; // 可继承处理器
  tags: string[] = [];                             // 当前标签
  inheritableTags: string[] = [];                  // 可继承标签
  metadata: Record<string, unknown> = {};
  inheritableMetadata: Record<string, unknown> = {};
  public _parentRunId?: string;                    // 父 run ID
}
```

"可继承"（inheritable）vs "普通"的区别：
- 可继承：传播到子 run（如链内的 LLM 也使用）
- 普通（非继承）：只在当前 run 使用

### `handleLLMStart` / `handleChatModelStart` — run 创建事件

```typescript
async handleLLMStart(llm, prompts, runId?, ...): Promise<CallbackManagerForLLMRun[]>
```

**关键设计**：对 `BaseTracer` 处理器，同步创建 run 记录（避免异步 race condition）：

```typescript
if (isBaseTracer(handler)) {
  // 同步创建 run（不等待）
  handler._createRunForLLMStart(llm, [prompt], runId_, this._parentRunId, ...);
}
// 然后异步调用处理器方法
return consumeCallback(async () => {
  await handler.handleLLMStart?.(llm, [prompt], runId_, this._parentRunId, ...);
}, handler.awaitHandlers);
```

这个设计解决了一个微妙的并发问题：若 `handleLLMStart` 在后台运行（`awaitHandlers=false`），后续的 `handleLLMNewToken` 可能在 start 未完成前触发。通过先同步调用 `_createRunForLLMStart` 创建 run 记录，确保 tracer 的 `runMap` 中已有此 run 的条目。

### 多 prompt 处理

`handleLLMStart` 和 `handleChatModelStart` 支持批量 prompt：

```typescript
return Promise.all(
  prompts.map(async (prompt, idx) => {
    // 只有 idx === 0 时使用传入的 runId，其他 prompt 生成新 UUID
    const runId_ = idx === 0 && runId ? runId : uuidv7();
    // ...
    return new CallbackManagerForLLMRun(runId_, ...);
  })
);
```

每个 prompt 对应独立的 run ID，返回数组。

### `handleChainStart` / `handleToolStart` / `handleRetrieverStart`

与 LLM start 类似，但每次调用只对应一个 run（非数组）：

```typescript
async handleChainStart(chain, inputs, runId = uuidv7(), ...): Promise<CallbackManagerForChainRun>
```

返回一个 `CallbackManagerForChainRun`，后续通过它触发 `handleChainEnd` 或 `handleChainError`。

### 处理器管理方法

```typescript
addHandler(handler, inherit = true)   // 添加处理器（默认可继承）
removeHandler(handler)                  // 移除处理器
setHandlers(handlers, inherit = true)   // 替换所有处理器
addTags(tags, inherit = true)          // 添加标签
removeTags(tags)                        // 移除标签
addMetadata(metadata, inherit = true)  // 添加元数据
removeMetadata(metadata)               // 移除元数据
```

### `copy(additionalHandlers?, inherit?)` 方法

创建 `CallbackManager` 的副本，同时可以附加额外处理器：

```typescript
copy(additionalHandlers: BaseCallbackHandler[] = [], inherit = true): CallbackManager
```

自动避免重复添加 `console_callback_handler`：
```typescript
if (manager.handlers.filter(h => h.name === "console_callback_handler")
    .some(h => h.name === handler.name)) {
  continue;
}
```

### `CallbackManager.configure()` 静态方法（关键）

```typescript
static configure(
  inheritableHandlers?: Callbacks,
  localHandlers?: Callbacks,
  inheritableTags?: string[],
  localTags?: string[],
  inheritableMetadata?: Record<string, unknown>,
  localMetadata?: Record<string, unknown>,
  options?: CallbackManagerOptions
): CallbackManager | undefined
```

工厂方法，用于在每次 Runnable 调用前构造最终的 `CallbackManager`：

```
用户传入的 handlers（可继承）
          ↓
    创建新 CallbackManager
          ↓
    合并本地处理器（不可继承）
          ↓
    检查是否开启 verbose（添加 ConsoleCallbackHandler）
          ↓
    检查是否开启 LangSmith 追踪（添加 LangChainTracer）
          ↓
    合并 tags 和 metadata
          ↓
    返回最终 CallbackManager
```

**LangSmith 集成**：
- 通过环境变量 `LANGCHAIN_TRACING_V2=true` 自动启用
- 若检测到 `traceable` 的 RunTree（LangSmith traceable 装饰器），自动集成

**禁用追踪**：
```typescript
if (traceableRunTree?.tracingEnabled === false && callbackManager) {
  // 移除所有 langchain_tracer 处理器
  callbackManager.handlers
    .filter(h => h.name === "langchain_tracer")
    .forEach(tracer => callbackManager.removeHandler(tracer));
}
```

### `CallbackManager.fromHandlers(handlers)` 静态工厂

```typescript
static fromHandlers(handlers: CallbackHandlerMethods) {
  class Handler extends BaseCallbackHandler {
    name = uuidv7();
    constructor() { super(); Object.assign(this, handlers); }
  }
  const manager = new this();
  manager.addHandler(new Handler());
  return manager;
}
```

快速创建包含一个处理器的 CallbackManager，无需定义处理器类。

## Run 生命周期事件流

```
handleLLMStart → CallbackManagerForLLMRun
    ├── handleLLMNewToken (流式)
    ├── handleChatModelStreamEvent (流式，新版)
    ├── handleLLMEnd (成功结束)
    └── handleLLMError (失败)

handleChainStart → CallbackManagerForChainRun
    ├── handleText
    ├── handleAgentAction
    ├── handleAgentEnd
    ├── handleChainEnd (成功结束)
    └── handleChainError (失败)

handleToolStart → CallbackManagerForToolRun
    ├── handleToolEvent (流式)
    ├── handleToolEnd (成功结束)
    └── handleToolError (失败)
```

## 与 Runnable 的集成

在 `Runnable._callWithConfig` 中，每次调用前会通过 `CallbackManager.configure` 构建 CallbackManager，注入到运行配置中。整个调用链的 callbacks 传播路径：

```
用户调用 chain.invoke(input, { callbacks: [myHandler] })
         ↓
CallbackManager.configure(callbacks, ...)
         ↓
_callWithConfig → handleChainStart → CallbackManagerForChainRun
         ↓
子 Runnable 使用 runManager.getChild() 构建子 CallbackManager
         ↓
子 Runnable 的 handleXxxStart → 子 CallbackManagerForXxxRun
```

## 与其他文件的关系

- **依赖**：
  - `base.ts` — `BaseCallbackHandler`
  - `promises.ts` — `consumeCallback`（异步回调管理）
  - `../tracers/console.js` — `ConsoleCallbackHandler`（verbose 模式）
  - `../tracers/tracer_langchain.js` — `LangChainTracer`（追踪）
  - `../tracers/base.js` — `isBaseTracer`（检测 tracer 类型）
- **被使用**：
  - 所有 Runnable 子类（通过 `_callWithConfig`）
  - `../tools/index.ts` — 工具执行
  - `../language_models/base.ts` — LLM/ChatModel 调用
