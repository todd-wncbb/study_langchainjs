# chat_history.ts — 对话历史抽象

## 概述

`chat_history.ts` 定义了聊天消息历史（Chat Message History）的抽象基类和内存实现。消息历史负责持久化存储对话中的消息序列，是实现多轮对话的核心存储层。

---

## 类层次结构

```
Serializable
├── BaseChatMessageHistory         （旧版抽象基类，addUserMessage/addAIMessage 为抽象方法）
└── BaseListChatMessageHistory     （新版抽象基类，addUserMessage/addAIMessage 提供默认实现）
    └── InMemoryChatMessageHistory （内存实现）
```

文件顶部有注释 `// TODO: Combine into one class for 0.2`，说明这两个抽象类在 0.2 版本中计划合并。

---

## `BaseChatMessageHistory` 抽象类

```typescript
export abstract class BaseChatMessageHistory extends Serializable {
  public abstract getMessages(): Promise<BaseMessage[]>;
  public abstract addMessage(message: BaseMessage): Promise<void>;
  public abstract addUserMessage(message: string): Promise<void>;  // 抽象
  public abstract addAIMessage(message: string): Promise<void>;    // 抽象
  public async addMessages(messages: BaseMessage[]): Promise<void>;
  public abstract clear(): Promise<void>;
}
```

### 与 `BaseListChatMessageHistory` 的区别

在 `BaseChatMessageHistory` 中，`addUserMessage` 和 `addAIMessage` 是**抽象方法**，子类必须自行实现。这给旧版外部存储（Redis、PostgreSQL 等集成）更多控制权，但也增加了实现负担。

### `addMessages(messages)` 默认实现

```typescript
public async addMessages(messages: BaseMessage[]): Promise<void> {
  for (const message of messages) {
    await this.addMessage(message);
  }
}
```

默认实现是逐条串行调用 `addMessage`。子类应覆盖此方法以实现批量写入，减少到存储后端的往返次数（round-trips）。

---

## `BaseListChatMessageHistory` 抽象类

```typescript
export abstract class BaseListChatMessageHistory extends Serializable {
  public abstract getMessages(): Promise<BaseMessage[]>;
  public abstract addMessage(message: BaseMessage): Promise<void>;
  public addUserMessage(message: string): Promise<void>;  // 非抽象，有默认实现
  public addAIMessage(message: string): Promise<void>;    // 非抽象，有默认实现
  public async addMessages(messages: BaseMessage[]): Promise<void>;
  public clear(): Promise<void>;  // 默认抛出 "Not implemented"
}
```

### 便捷方法的默认实现

```typescript
public addUserMessage(message: string): Promise<void> {
  return this.addMessage(new HumanMessage(message));
}

public addAIMessage(message: string): Promise<void> {
  return this.addMessage(new AIMessage(message));
}
```

`addUserMessage` 和 `addAIMessage` 提供了默认实现，分别将字符串包装为 `HumanMessage` 和 `AIMessage` 后调用 `addMessage`。子类只需实现 `addMessage` 即可获得这两个便捷方法。

注释明确标注这两个方法是"便利方法"，建议代码优先使用 `addMessages` 批量接口。

### `clear()` 的默认实现

```typescript
public clear(): Promise<void> {
  throw new Error("Not implemented.");
}
```

`clear` 是非抽象方法但默认抛出错误，子类需要根据存储后端的能力决定是否实现。

---

## `InMemoryChatMessageHistory` 类

```typescript
export class InMemoryChatMessageHistory extends BaseListChatMessageHistory {
  lc_namespace = ["langchain", "stores", "message", "in_memory"];

  private messages: BaseMessage[] = [];

  constructor(messages?: BaseMessage[]) {
    super(...arguments);
    this.messages = messages ?? [];
  }

  async getMessages(): Promise<BaseMessage[]> {
    return this.messages;
  }

  async addMessage(message: BaseMessage) {
    this.messages.push(message);
  }

  async clear() {
    this.messages = [];
  }
}
```

### 设计要点

1. **`lc_namespace`**：`["langchain", "stores", "message", "in_memory"]`，支持序列化/反序列化。
2. **内存数组**：消息存储在 `private messages: BaseMessage[]` 中，进程重启后数据丢失。
3. **构造函数支持初始化**：可传入 `messages?: BaseMessage[]` 预填充历史记录，便于测试和快照恢复。
4. **`getMessages` 返回引用**：直接返回内部数组引用，不做拷贝。调用方不应修改返回的数组。
5. **`clear` 重新赋值**：将 `this.messages` 替换为新的空数组，而不是调用 `.length = 0`，保证原引用不被外部修改。

---

## 使用示例

```typescript
// 基础使用
const history = new InMemoryChatMessageHistory();
await history.addUserMessage("你好！");
await history.addAIMessage("你好，有什么可以帮你？");
const messages = await history.getMessages();
// [HumanMessage("你好！"), AIMessage("你好，有什么可以帮你？")]

// 批量添加（推荐）
await history.addMessages([
  new HumanMessage("第一个问题"),
  new AIMessage("第一个回答"),
  new HumanMessage("第二个问题"),
]);

// 带初始消息构造
const history2 = new InMemoryChatMessageHistory([
  new HumanMessage("历史消息1"),
  new AIMessage("历史回答1"),
]);
```

---

## 实现自定义消息历史

继承 `BaseListChatMessageHistory` 只需实现两个方法：

```typescript
class RedisMessageHistory extends BaseListChatMessageHistory {
  lc_namespace = ["my_package", "redis_history"];

  async getMessages(): Promise<BaseMessage[]> {
    // 从 Redis 读取消息并反序列化
  }

  async addMessage(message: BaseMessage): Promise<void> {
    // 序列化并写入 Redis
  }

  // 可选：覆盖 addMessages 实现批量写入（pipeline）
  async addMessages(messages: BaseMessage[]): Promise<void> {
    // 使用 Redis pipeline 批量写入
  }
}
```

---

## 与其他文件的关系

- **`load/serializable.ts`**：两个基类都继承 `Serializable`，支持 `lc_namespace` 序列化。
- **`messages/index.ts`**：`HumanMessage`、`AIMessage`、`BaseMessage` 类型来源。
- **`memory.ts`**：`BaseMemory` 通常将 `BaseChatMessageHistory` 作为存储后端。
- **各集成包**：Redis、DynamoDB、MongoDB 等集成包实现 `BaseListChatMessageHistory`。
