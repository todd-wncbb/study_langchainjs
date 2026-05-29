# language_models/base.ts — 语言模型基础层

## 文件概述

`base.ts` 是所有语言模型（LLM / Chat Model）的**最底层基类**，定义了模型的通用能力约定、缓存机制、token 计数、结构化输出接口，以及一批工具函数。它是 langchain-core 语言模型子系统的根基，所有具体模型实现都要沿此继承链延伸。

继承链：
```
Runnable (runnables/base.ts)
  └── BaseLangChain          ← 本文件
        └── BaseLanguageModel  ← 本文件
              ├── BaseLLM      (llms.ts)
              └── BaseChatModel (chat_models.ts)
```

---

## 工具函数

### `getModelNameForTiktoken(modelName: string): TiktokenModel`

将 LangChain 内部的模型名称映射到 tiktoken 能识别的标准名称。
- `gpt-3.5-turbo-16k-*` → `"gpt-3.5-turbo-16k"`
- `gpt-4-*` → `"gpt-4"`
- 其他保持原样

### `getModelContextSize(modelName: string): number`

返回模型的上下文窗口大小（最大输入 token 数）。内置 GPT-3.5/4/4o、Claude 2/3、Gemini 系列的已知上下文大小。未知模型默认返回 `4097`。

### `calculateMaxTokens({ prompt, modelName })`

计算给定 prompt 实际还能塞多少 token：`contextSize - promptTokens`。内部用 tiktoken 精确计数，tiktoken 不可用时以 `字符数 / 4` 近似。

### `isOpenAITool(tool: unknown): tool is ToolDefinition`

类型守卫：判断一个对象是否符合 OpenAI 工具格式（`{ type: "function", function: { name, parameters } }`）。

---

## 核心接口与类型

### `BaseLangChainParams`

```typescript
interface BaseLangChainParams {
  verbose?: boolean;
  callbacks?: Callbacks;
  tags?: string[];
  metadata?: Record<string, unknown>;
}
```

所有 LangChain 组件共享的基础参数。`metadata` 中会自动注入 `versions.@langchain/core`。

### `FunctionDefinition` / `ToolDefinition`

描述 OpenAI 风格的函数/工具定义：
- `FunctionDefinition`: 含 `name`、`parameters`（JSON Schema）、`description`
- `ToolDefinition`: `{ type: "function"; function: FunctionDefinition }`

### `BaseLanguageModelCallOptions`

继承自 `RunnableConfig`，新增：
- `stop?: string[]` — 停止词列表
- `ls_structured_output_format` — 供 LangSmith tracing 记录结构化输出格式信息

### `StructuredOutputMethodOptions`

调用 `withStructuredOutput` 时的选项：
| 字段 | 类型 | 说明 |
|------|------|------|
| `name` | `string` | 函数名称 |
| `method` | `"functionCalling" \| "jsonMode" \| "jsonSchema"` | 结构化输出实现方式 |
| `includeRaw` | `boolean` | 是否同时返回原始 message |
| `strict` | `boolean` | 仅 OpenAI 支持的严格模式 |

---

## BaseLangChain 类

```typescript
abstract class BaseLangChain<RunInput, RunOutput, CallOptions> 
  extends Runnable<RunInput, RunOutput, CallOptions>
```

添加了：
- `verbose: boolean` — 是否打印响应文本（默认 false）
- `callbacks?: Callbacks` — 回调处理器
- `tags?: string[]` — 运行标签，传播到 LangSmith
- `metadata?: Record<string, unknown>` — 运行元数据
- `_addVersion(pkg, version)` — 向 metadata 注入版本信息

`lc_attributes` 返回 `{ callbacks: undefined, verbose: undefined }` 确保这两个字段不被序列化到 JSON。

---

## BaseLanguageModel 类（核心）

```typescript
abstract class BaseLanguageModel<RunOutput, CallOptions>
  extends BaseLangChain<BaseLanguageModelInput, RunOutput, CallOptions>
```

### 关键属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `caller` | `AsyncCaller` | 控制并发/重试的调用器 |
| `cache` | `BaseCache \| undefined` | 响应缓存，可传对象或 `true`（全局内存缓存）|
| `callKeys` | `string[]` | 被认可为调用选项的 key 列表 |

### 构造器逻辑

```typescript
constructor({ callbacks, callbackManager, ...params }: BaseLanguageModelParams)
```

- 向下兼容旧版 `callbackManager` 参数（已废弃）
- `cache` 参数为 `true` 时使用 `InMemoryCache.global()` 全局单例
- 初始化 `AsyncCaller` 以控制并发/重试

### `getNumTokens(content: MessageContent): Promise<number>`

计算消息内容的 token 数：
1. 先把 `MessageContent`（可能是字符串或内容块数组）拼成纯文本
2. 尝试用 tiktoken 精确计数（懒加载 `_encoding`）
3. tiktoken 不可用时退化为 `字符数 / 4`

### `_getSerializedCacheKeyParametersForCall(callOptions)`

为缓存查找生成唯一 key，包含：`_identifyingParams()` + call options（排除 `config`）+ `_type` + `_model`，对所有条目排序后拼接。

### `withStructuredOutput?` (可选方法)

抽象声明了多个重载，具体实现在 `BaseChatModel`。支持 Zod v3/v4、Standard Schema、原始 JSON Schema 三种入参，返回 `Runnable<input, RunOutput>` 或 `Runnable<input, { raw, parsed }>`。

### `profile`（getter）

默认返回 `{}`，子类可覆盖，类型为 `ModelProfile`（见 `profile.ts`）。

### `_filterInvocationParamsForTracing(params)`

过滤掉 `tools`、`functions`、`messages`、`response_format` 等大型字段，避免存入 tracing 元数据。

---

## TokenUsage 接口

```typescript
interface TokenUsage {
  completionTokens?: number;
  promptTokens?: number;
  totalTokens?: number;
}
```

LLM 调用返回值中的 token 用量统计（三个字段均可选，以兼容各种 provider）。

---

## 关键设计思路

1. **多态输入**：`BaseLanguageModelInput` = `string | BaseMessageLike[] | BasePromptValueInterface`，`_convertInputToPromptValue` 统一转换为 `BasePromptValueInterface`，让上层无需关心格式。

2. **缓存抽象**：不依赖具体缓存实现，只需满足 `BaseCache` 接口；`true` 时自动共享全局内存缓存，跨实例有效。

3. **AsyncCaller**：所有子类的外部 API 调用都应通过 `this.caller` 包装，自动享有重试 + 并发控制。

4. **版本追踪**：构造器自动将 `@langchain/core` 版本写入 `metadata.versions`，方便调试和 tracing。

---

## 与其他文件的关系

| 文件 | 关系 |
|------|------|
| `runnables/base.ts` | 继承 `Runnable`，具备 `pipe/stream/invoke` |
| `caches/index.ts` | `BaseCache` 接口 |
| `callbacks/manager.ts` | `Callbacks`, `CallbackManager` |
| `utils/async_caller.ts` | `AsyncCaller`，并发/重试控制 |
| `utils/tiktoken.ts` | `encodingForModel`，token 计数 |
| `prompt_values.ts` | `BasePromptValueInterface`，输入类型 |
| `outputs.ts` | `LLMResult`，输出类型 |
| `language_models/profile.ts` | `ModelProfile`，能力描述 |
| `language_models/chat_models.ts` | `BaseChatModel` 继承此类 |
| `language_models/llms.ts` | `BaseLLM` 继承此类 |
