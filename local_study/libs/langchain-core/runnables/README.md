# LangChain Core — Runnables 模块总览

**源码目录**: `libs/langchain-core/src/runnables/`

## 什么是 Runnable？

`Runnable` 是 LangChain 的核心抽象，代表一个**可被调用的工作单元**。任何实现了 `invoke`、`batch`、`stream` 等方法的对象都是 Runnable。

Runnable 的核心价值在于**可组合性**：任意两个 Runnable 可以通过 `pipe()` 操作符串联，形成新的 Runnable，而新 Runnable 依然具备完整的调用、批处理和流式能力。

---

## 架构图

```
┌─────────────────────────────────────────────────────────────────────┐
│                        RunnableInterface                             │
│  invoke() | batch() | stream() | transform() | getName()            │
└─────────────────────────────────────┬───────────────────────────────┘
                                      │ 实现
                    ┌─────────────────▼──────────────────┐
                    │         Runnable (抽象基类)          │
                    │  + pipe() | pick() | assign()        │
                    │  + withRetry() | withConfig()         │
                    │  + withFallbacks() | withListeners()  │
                    │  + streamLog() | streamEvents()       │
                    │  + asTool() | getGraph()              │
                    └──────────────────┬─────────────────-┘
                                       │ 继承
          ┌────────────────────────────┼────────────────────────────┐
          │                            │                            │
          ▼                            ▼                            ▼
┌─────────────────┐         ┌──────────────────┐         ┌──────────────────┐
│ RunnableSequence │         │   RunnableMap    │         │  RunnableBinding │
│  (串行执行链)   │         │  (并行执行字典)  │         │  (配置绑定包装)  │
│  pipe() 的结果  │         │  RunnableParallel │         │  withConfig()    │
│  from([a,b,c])  │         │  from({k:v})      │         │  的结果          │
└─────────────────┘         └──────────────────┘         └────────┬─────────┘
                                                                   │ 继承
                                                          ┌────────▼──────────┐
                                                          │   RunnableRetry   │
                                                          │  (重试包装)       │
                                                          │  withRetry() 结果 │
                                                          └───────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                      其他内置 Runnable                               │
├─────────────────┬────────────────────┬──────────────────────────────┤
│ RunnableLambda  │  RunnablePassthrough│  RunnableWithFallbacks       │
│ (函数包装)      │  (恒等变换)         │  (备用回退)                  │
├─────────────────┼────────────────────┼──────────────────────────────┤
│  RunnableAssign │   RunnablePick      │  RunnableBranch              │
│ (字典扩展)      │  (字典选取)         │  (条件路由)                  │
├─────────────────┼────────────────────┼──────────────────────────────┤
│  RouterRunnable │  RunnableEach       │  RunnableToolLike            │
│ (键名路由)      │  (元素级处理)       │  (工具包装)                  │
├─────────────────┼────────────────────┼──────────────────────────────┤
│ RunnableTraceable│ RunnableWithMessage│                              │
│ (LangSmith追踪) │   History (已废弃)  │                              │
└─────────────────┴────────────────────┴──────────────────────────────┘
```

---

## 文件结构与职责

| 文件 | 主要内容 | 重要性 |
|------|----------|--------|
| [`types.ts`](./types.md) | `RunnableInterface`、`RunnableConfig`、`Edge`、`Node` 类型定义 | 核心类型契约 |
| [`config.ts`](./config.md) | `ensureConfig`、`mergeConfigs`、`patchConfig` 等配置工具函数 | 配置传递机制 |
| [`utils.ts`](./utils.md) | `isRunnableInterface`、`_RootEventFilter`、`toBase64Url` | 辅助工具 |
| [`iter.ts`](./iter.md) | 迭代器类型检测和上下文感知消费函数 | 流式处理基础 |
| [`base.ts`](./base.md) | **所有核心 Runnable 类** | ★★★ 最重要 |
| [`branch.ts`](./branch.md) | `RunnableBranch`（条件分支路由） | 动态路由 |
| [`passthrough.ts`](./passthrough.md) | `RunnablePassthrough`（透传与扩展） | 链式组合 |
| [`router.ts`](./router.md) | `RouterRunnable`（键名静态路由） | 静态路由 |
| [`graph.ts`](./graph.md) | `Graph` 类（图结构表示与可视化） | 链可视化 |
| [`graph_mermaid.ts`](./graph_mermaid.md) | Mermaid 语法生成与图片渲染 | 可视化渲染 |
| [`history.ts`](./history.md) | `RunnableWithMessageHistory`（对话历史，已废弃） | 历史管理 |
| [`wrappers.ts`](./wrappers.md) | `convertToHttpEventStream`（SSE 转换） | HTTP 流式 |

---

## LCEL（LangChain Expression Language）

LCEL 是使用 `pipe()` 操作符组合 Runnable 的声明式 DSL。

### 基本语法

```typescript
// 串行链（最常见）
const chain = promptTemplate.pipe(llm).pipe(outputParser);

// 等价于
const chain = RunnableSequence.from([promptTemplate, llm, outputParser]);

// 并行执行（RunnableMap）
const parallel = RunnableMap.from({
  joke: jokeChain,
  poem: poemChain,
});

// 嵌套组合
const fullChain = RunnableSequence.from([
  { question: new RunnablePassthrough(), context: retriever },
  prompt,
  llm,
  outputParser,
]);
```

### 自动强制转换规则

`pipe()` 接受 `RunnableLike`，即以下类型都会被自动转换：

| 输入类型 | 转换结果 |
|----------|----------|
| `(input) => output` | `RunnableLambda` |
| `{ key: runnable }` 对象 | `RunnableMap` |
| `Runnable` 实例 | 直接使用 |

---

## 调用方式

所有 Runnable 支持四种调用方式：

### 1. `invoke` — 单次调用

```typescript
const result = await chain.invoke(input, config?);
```

### 2. `batch` — 批量并发调用

```typescript
const results = await chain.batch(
  [input1, input2, input3],
  config?,
  { maxConcurrency: 5, returnExceptions: false }
);
```

### 3. `stream` — 流式输出

```typescript
const stream = await chain.stream(input, config?);
for await (const chunk of stream) {
  process.stdout.write(chunk);
}
```

### 4. `streamEvents` — 事件流（推荐用于调试和观测）

```typescript
const eventStream = chain.streamEvents(input, { version: "v2" });
for await (const event of eventStream) {
  if (event.event === "on_llm_stream") {
    process.stdout.write(event.data.chunk.content);
  }
}
```

---

## 流式处理原理

流式数据在链中的传播依赖 `transform` 方法：

```
用户调用 chain.stream(input)
         │
         ▼
RunnableSequence._streamIterator(input)
    │
    ├─ inputGenerator = function*() { yield input; }
    │
    ├─ gen1 = step[0].transform(inputGenerator)   ←── 懒执行
    ├─ gen2 = step[1].transform(gen1)              ←── 懒执行
    ├─ gen3 = step[2].transform(gen2)              ←── 懒执行
    │
    └─ for await (chunk of gen3) { yield chunk; }
              │
              └─ 拉取触发整个管道执行
```

**关键点**：
- `transform` 调用是懒执行的，只有消费者实际拉取数据时，上游才开始处理
- 支持流式的组件（LLM、解析器等）在收到每个 token 时立即 yield
- 不支持流式的组件会缓冲完整输入再处理
- 流式传播仅在链中每个步骤都支持时才能实现真正的端到端流式

---

## streamLog vs streamEvents

| 维度 | `streamLog` | `streamEvents` v2 |
|------|-------------|-------------------|
| 状态 | **已废弃** | **推荐** |
| 输出类型 | `RunLogPatch`（JSON Patch 操作） | `StreamEvent`（结构化事件） |
| 数据模型 | 增量状态，需累积 | 离散事件，自包含 |
| 自定义事件 | 不支持 | 支持（`dispatchCustomEvent`） |
| SSE 编码 | 不支持 | 支持（`encoding: "text/event-stream"`） |
| 实现机制 | `LogStreamCallbackHandler` | `EventStreamCallbackHandler` |

```typescript
// streamEvents v2 示例
for await (const event of chain.streamEvents(input, { version: "v2" })) {
  // event.event: "on_chain_start" | "on_llm_stream" | "on_chain_end" | ...
  // event.name: Runnable 名称
  // event.run_id: 此次运行唯一 ID
  // event.data: { input?, output?, chunk? }
}
```

---

## 配置传递机制

`RunnableConfig` 在整个调用链中传递，携带：

```typescript
{
  callbacks,        // 回调处理器（追踪、日志）
  tags,             // 标签（用于过滤和追踪）
  metadata,         // 元数据（附加到追踪记录）
  configurable,     // 运行时可配置字段（模型名称、session ID 等）
  recursionLimit,   // 递归深度限制（默认 25）
  maxConcurrency,   // 最大并发数
  timeout,          // 超时（ms，被转换为 AbortSignal）
  signal,           // 取消信号
}
```

**传播流程**：
```
用户 config → ensureConfig() → getCallbackManagerForConfig()
                                    │
                                    ▼
                   每个子步骤: patchConfig(config, { callbacks: runManager.getChild() })
```

---

## 各 Runnable 类的关系图

```
Runnable (抽象基类)
├── RunnableSequence      — pipe() 的结果，串行链
├── RunnableMap           — 并行键值映射
│   └── RunnableParallel  — RunnableMap 的别名
├── RunnableBinding       — withConfig() 的结果，配置绑定
│   └── RunnableRetry     — withRetry() 的结果，重试包装
│       └── (也是 RunnableToolLike 的祖先)
├── RunnableEach          — 元素级处理（batch 的封装）
├── RunnableWithFallbacks — withFallbacks() 的结果，备用链
├── RunnableLambda        — 函数包装（最灵活）
│   └── (内部可能构造为 RunnableTraceable)
├── RunnableTraceable     — LangSmith traceable 函数包装
├── RunnableAssign        — 字典扩展
├── RunnablePick          — 字典选取
├── RunnableBranch        — 条件路由（if-else）
├── RouterRunnable        — 键名路由（switch-case）
├── RunnablePassthrough   — 恒等变换
├── RunnableToolLike      — 工具包装（asTool() 的结果）
└── RunnableWithMessageHistory  — 对话历史管理（已废弃）
```

---

## 快速上手示例

### 基础 RAG 链

```typescript
import { ChatOpenAI } from "@langchain/openai";
import { PromptTemplate } from "@langchain/core/prompts";
import { StringOutputParser } from "@langchain/core/output_parsers";
import { RunnablePassthrough, RunnableSequence } from "@langchain/core/runnables";

const prompt = PromptTemplate.fromTemplate(
  "Context: {context}\nQuestion: {question}\nAnswer:"
);

const chain = RunnableSequence.from([
  {
    question: new RunnablePassthrough(),
    context: retriever,
  },
  prompt,
  new ChatOpenAI({ model: "gpt-4o-mini" }),
  new StringOutputParser(),
]);

// 流式调用
const stream = await chain.stream("What is LangChain?");
for await (const chunk of stream) {
  process.stdout.write(chunk);
}
```

### 带重试和回退的链

```typescript
const primaryLLM = new ChatOpenAI({ model: "gpt-4o" });
const fallbackLLM = new ChatOpenAI({ model: "gpt-4o-mini" });

const robustChain = prompt
  .pipe(primaryLLM.withRetry({ stopAfterAttempt: 3 }))
  .pipe(outputParser)
  .withFallbacks([prompt.pipe(fallbackLLM).pipe(outputParser)]);
```

### 观测链的内部事件

```typescript
const eventStream = robustChain.streamEvents(input, { version: "v2" });
for await (const event of eventStream) {
  if (event.event === "on_llm_stream") {
    console.log(`[${event.name}] token:`, event.data.chunk.content);
  } else if (event.event === "on_chain_end") {
    console.log(`[${event.name}] 完成`);
  }
}
```
