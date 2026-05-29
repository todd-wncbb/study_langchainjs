# modifier.ts — 消息修改器

## 概述

`modifier.ts` 定义了 `RemoveMessage`，一种特殊的"虚拟消息"类型，用于向 LangGraph 状态图指示应从消息历史中删除某条消息。`RemoveMessage` 本身不携带实质内容，而是通过其 `id` 字段标识要删除的目标消息。

---

## 接口与类

### `RemoveMessageFields<TStructure>`

```ts
export interface RemoveMessageFields<
  TStructure extends MessageStructure = MessageStructure,
> extends Omit<BaseMessageFields<TStructure, "remove">, "content"> {
  id: string;  // 要删除的目标消息的 ID（必填）
}
```

注意：`content` 被从 `BaseMessageFields` 中排除（`Omit`），因为 `RemoveMessage` 不需要内容，构造函数内部强制将 `content` 设为空数组。

---

### `RemoveMessage<TStructure>`

```ts
export class RemoveMessage<TStructure extends MessageStructure = MessageStructure>
  extends BaseMessage<TStructure, "remove">
{
  readonly type = "remove" as const;
  id: string;

  constructor(fields: RemoveMessageFields<TStructure>) {
    super({
      ...fields,
      content: [],  // 强制空内容
    });
    this.id = fields.id;
  }

  override get _printableFields(): Record<string, unknown> {
    return {
      ...super._printableFields,
      id: this.id,
    };
  }

  static isInstance(obj: unknown): obj is RemoveMessage {
    return super.isInstance(obj) && obj.type === "remove";
  }
}
```

---

## 使用场景

`RemoveMessage` 主要用于 LangGraph 的 `MessagesAnnotation`（消息状态图）中，当某条消息需要从对话历史中删除时，向 reducer 发送一个 `RemoveMessage` 以指示删除操作：

```ts
// LangGraph 用例（概念示例）
import { RemoveMessage } from "@langchain/core/messages";

// 删除 ID 为 "msg-001" 的消息
const removeOp = new RemoveMessage({ id: "msg-001" });

// 在 LangGraph reducer 中处理
function messagesReducer(state, updates) {
  const removes = updates.filter(RemoveMessage.isInstance);
  const adds = updates.filter(m => !RemoveMessage.isInstance(m));
  
  const newState = state.filter(m => !removes.some(r => r.id === m.id));
  return [...newState, ...adds];
}
```

---

## `RemoveMessage` 在 `transformers.ts` 中的注册

在 `_MSG_CHUNK_MAP` 中，`"remove"` 类型的 message 和 messageChunk 都映射到 `RemoveMessage`（因为没有 `RemoveMessageChunk` 类）：

```ts
remove: {
  message: RemoveMessage,
  messageChunk: RemoveMessage,  // RemoveMessage does not have a chunk class.
},
```

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|----------|------|
| `base.ts` | `BaseMessage`、`BaseMessageFields` |
| `message.ts` | `MessageStructure` |

`RemoveMessage` 被以下文件引用：
- `utils.ts`：`_constructMessageFromParams` 中处理 `"remove"` 类型。
- `transformers.ts`：`MessageUnion`、`MessageChunkUnion` 类型中包含 `RemoveMessage`；`_MSG_CHUNK_MAP` 中注册。
