# history.ts — 对话历史管理 Runnable（已废弃）

**文件路径**: `libs/langchain-core/src/runnables/history.ts`

## 概述

该文件实现了 `RunnableWithMessageHistory`，用于在 LCEL 链中自动管理对话历史。它拦截链的输入输出，将消息追加到历史存储中，并在每次调用时将历史消息注入链的输入。

> **废弃说明**：该类已被标记为 `@deprecated`，推荐使用 **LangGraph 的内置持久化机制**代替。LangGraph 提供更细粒度的状态管理和检查点功能。

---

## 类型定义

### `GetSessionHistoryCallable`

```typescript
type GetSessionHistoryCallable = (
  ...args: Array<any>
) => Promise<BaseChatMessageHistory | BaseListChatMessageHistory>
  | BaseChatMessageHistory
  | BaseListChatMessageHistory;
```

根据 session ID（或其他参数）获取历史存储对象的工厂函数。可以返回 `BaseChatMessageHistory`（标准历史）或 `BaseListChatMessageHistory`（列表格式历史）。

### `RunnableWithMessageHistoryInputs<RunInput, RunOutput>`

```typescript
export interface RunnableWithMessageHistoryInputs<RunInput, RunOutput>
  extends Omit<RunnableBindingArgs<RunInput, RunOutput>, "bound" | "config"> {
  runnable: Runnable<RunInput, RunOutput>;     // 被包装的链
  getMessageHistory: GetSessionHistoryCallable; // 历史存储工厂
  inputMessagesKey?: string;   // 输入中用于提取用户消息的键名
  outputMessagesKey?: string;  // 输出中用于提取 AI 消息的键名
  historyMessagesKey?: string; // 注入历史消息到输入的键名
  config?: RunnableConfig;
}
```

---

## `RunnableWithMessageHistory<RunInput, RunOutput>`

```typescript
export class RunnableWithMessageHistory<RunInput, RunOutput>
  extends RunnableBinding<RunInput, RunOutput>
```

继承 `RunnableBinding`，在调用时透明地处理历史消息的读写。

### 核心属性

```typescript
runnable: Runnable<RunInput, RunOutput>;        // 原始链
inputMessagesKey?: string;                       // 从输入中读取用户消息的键
outputMessagesKey?: string;                      // 从输出中读取 AI 消息的键
historyMessagesKey?: string;                     // 注入历史消息到输入的键
getMessageHistory: GetSessionHistoryCallable;    // 历史工厂函数
```

---

### 构造函数中的链构建

构造函数内部自动构建了一个包含历史管理的新链：

```typescript
constructor(fields) {
  // 1. 创建历史加载 Lambda
  let historyChain = RunnableLambda.from((input, options) =>
    this._enterHistory(input, options ?? {})
  ).withConfig({ runName: "loadHistory" });

  // 2. 若配置了 historyMessagesKey，用 assign 将历史注入到指定键
  const messagesKey = fields.historyMessagesKey ?? fields.inputMessagesKey;
  if (messagesKey) {
    historyChain = RunnablePassthrough.assign({
      [messagesKey]: historyChain,  // 将历史消息赋值给指定键
    }).withConfig({ runName: "insertHistory" });
  }

  // 3. 构建完整的绑定链：历史注入 → 原始链（带退出钩子）
  const bound = historyChain
    .pipe(
      fields.runnable.withListeners({
        onEnd: (run, config) => this._exitHistory(run, config ?? {}),
      })
    )
    .withConfig({ runName: "RunnableWithMessageHistory" });

  super({ ...fields, config: fields.config ?? {}, bound });
}
```

**链结构**：
```
用户输入
  ↓
[loadHistory] 加载历史消息
  ↓（若有 historyMessagesKey）
[insertHistory] 将历史注入到输入的 messagesKey 字段
  ↓
[原始链]（runnable）
  ↓（onEnd 钩子）
[exitHistory] 将输入/输出消息保存到历史
  ↓
输出
```

---

### `_getInputMessages` 方法

```typescript
_getInputMessages(inputValue): Array<BaseMessage>
```

从各种格式的输入中提取用户消息：

| 输入类型 | 处理方式 |
|----------|----------|
| `string` | 包装为 `[new HumanMessage(str)]` |
| `BaseMessage` | 包装为 `[message]` |
| `BaseMessage[]` | 直接返回 |
| `Record<string, any>` | 按 `inputMessagesKey` 或单键提取后递归处理 |

若输入是嵌套数组（如某些 chat model 的输入格式），会取 `inputValue[key][0]`。

---

### `_getOutputMessages` 方法

```typescript
_getOutputMessages(outputValue): Array<BaseMessage>
```

从各种格式的输出中提取 AI 消息：

| 输出类型 | 处理方式 |
|----------|----------|
| `string` | 包装为 `[new AIMessage(str)]` |
| `BaseMessage` | 包装为 `[message]` |
| `BaseMessage[]` | 直接返回 |
| `Record<string, any>` | 按 `outputMessagesKey` 或单键提取，特殊处理 `generations` 格式 |

特殊处理：若输出包含 `generations` 字段（直接包装 LLM 而非 Chain），提取 `generations[0][0].message`。

---

### `_enterHistory` 方法

```typescript
async _enterHistory(input: any, kwargs?: RunnableConfig): Promise<BaseMessage[]>
```

在链执行前加载历史消息：

```typescript
// kwargs?.configurable?.messageHistory 由 _mergeConfig 注入
const history = kwargs?.configurable?.messageHistory;
const messages = await history.getMessages();

if (this.historyMessagesKey === undefined) {
  // 无 historyMessagesKey：将历史消息与当前输入消息合并
  return messages.concat(this._getInputMessages(input));
}
// 有 historyMessagesKey：只返回历史消息（当前输入保持原位）
return messages;
```

---

### `_exitHistory` 方法

```typescript
async _exitHistory(run: Run, config: RunnableConfig): Promise<void>
```

在链执行后保存消息到历史：

```typescript
const history = config.configurable?.messageHistory;

// 提取输入消息（处理嵌套数组格式）
let inputMessages = this._getInputMessages(run.inputs);

// 若历史消息已被前置到输入中，去除历史部分以避免重复保存
if (this.historyMessagesKey === undefined) {
  const existingMessages = await history.getMessages();
  inputMessages = inputMessages.slice(existingMessages.length);
}

// 提取输出消息
const outputMessages = this._getOutputMessages(run.outputs);

// 保存 [用户输入, AI 输出] 到历史
await history.addMessages([...inputMessages, ...outputMessages]);
```

---

### `_mergeConfig` 方法（关键）

```typescript
async _mergeConfig(...configs) {
  const config = await super._mergeConfig(...configs);
  
  // 验证 sessionId 存在
  if (!config.configurable?.sessionId) {
    throw new Error(
      `sessionId is required. Pass it in as part of the config argument to .invoke() or .stream()\n` +
      `eg. chain.invoke(input, { configurable: { sessionId: "123" } })`
    );
  }
  
  // 用 sessionId 获取历史存储，注入到 configurable.messageHistory
  const { sessionId } = config.configurable;
  config.configurable.messageHistory = await this.getMessageHistory(sessionId);
  
  return config;
}
```

**关键设计**：`messageHistory` 对象通过 `configurable.messageHistory` 在 `_enterHistory` 和 `_exitHistory` 之间共享，无需额外的状态存储。

---

## 完整使用示例

```typescript
import { ChatPromptTemplate, MessagesPlaceholder } from "@langchain/core/prompts";
import { ChatAnthropic } from "@langchain/anthropic";

const prompt = ChatPromptTemplate.fromMessages([
  ["system", "You're an assistant who's good at {ability}"],
  new MessagesPlaceholder("history"),  // 历史消息占位符
  ["human", "{question}"],
]);

const chain = prompt.pipe(new ChatAnthropic({}));

const chainWithHistory = new RunnableWithMessageHistory({
  runnable: chain,
  getMessageHistory: (sessionId) => new InMemoryChatMessageHistory(),
  inputMessagesKey: "question",    // 从 { question: "..." } 中提取用户消息
  historyMessagesKey: "history",   // 将历史消息注入到 {history: [...]}
});

// 第一次调用
await chainWithHistory.invoke(
  { ability: "math", question: "What is 2+2?" },
  { configurable: { sessionId: "user123" } }  // 必须提供 sessionId
);

// 第二次调用，自动携带上一次的对话历史
await chainWithHistory.invoke(
  { ability: "math", question: "What about 3+3?" },
  { configurable: { sessionId: "user123" } }
);
```

---

## 与 LangGraph 的对比

| 特性 | `RunnableWithMessageHistory` | LangGraph 内置持久化 |
|------|------------------------------|---------------------|
| 状态 | 已废弃 | 推荐 |
| 检查点 | 不支持 | 支持（可恢复中断的执行） |
| 状态粒度 | 仅消息列表 | 任意状态对象 |
| 多轮交互 | 线性（顺序对话） | 支持复杂的图状态机 |
| 流式支持 | 基本支持 | 完整支持 |
| 时间旅行 | 不支持 | 支持 |
