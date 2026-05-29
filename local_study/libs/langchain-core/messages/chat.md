# chat.ts — 通用聊天消息类

## 概述

`chat.ts` 定义了 `ChatMessage` 与 `ChatMessageChunk`，代表携带任意自定义角色（role）的通用消息。类型标识符为 `"generic"`（区别于 `"ai"`、`"human"` 等预定义类型），适用于无法映射到标准消息类型的场景（如自定义 agent 角色、provider 扩展角色等）。

---

## 接口与类

### `ChatMessageFields<TStructure>`

```ts
export interface ChatMessageFields<
  TStructure extends MessageStructure = MessageStructure,
> extends BaseMessageFields<TStructure, "generic"> {
  role: string;  // 自定义角色名（必填）
}
```

`role` 是 `ChatMessage` 的核心扩展字段，可以是任意字符串，如 `"assistant"`、`"moderator"`、`"custom_agent"` 等。

---

### `ChatMessage<TStructure>`

```ts
export class ChatMessage<TStructure extends MessageStructure = MessageStructure>
  extends BaseMessage<TStructure, "generic">
  implements ChatMessageFields<TStructure>
{
  static lc_name() { return "ChatMessage"; }
  readonly type = "generic" as const;
  role: string;

  static _chatMessageClass(): typeof ChatMessage {
    return ChatMessage;
  }
}
```

#### 构造函数重载

```ts
// 形式1：内容 + 角色
constructor(content: $InferMessageContent<TStructure, "generic">, role: string);

// 形式2：完整字段对象
constructor(fields: ChatMessageFields<TStructure>);
```

内部统一处理：若传入字符串/数组，则包装为 `{ content: fields, role: role! }`。

**示例**：

```ts
// 形式1
const msg = new ChatMessage("你好", "custom_bot");

// 形式2
const msg = new ChatMessage({ content: "你好", role: "custom_bot", id: "msg-001" });
```

#### `_printableFields`

```ts
override get _printableFields(): Record<string, unknown> {
  return {
    ...super._printableFields,
    role: this.role,  // 在 console.log 中额外显示 role
  };
}
```

---

### `ChatMessageChunk<TStructure>`

流式场景下的通用消息块，`concat` 时保持 `role` 不变（使用左侧块的 `role`）：

```ts
concat(chunk: ChatMessageChunk<TStructure>) {
  const Cls = this.constructor as Constructor<this>;
  return new Cls({
    content: mergeContent(this.content, chunk.content),
    additional_kwargs: _mergeDicts(this.additional_kwargs, chunk.additional_kwargs),
    response_metadata: _mergeDicts(this.response_metadata, chunk.response_metadata),
    role: this.role,           // 保留当前块的 role
    id: this.id ?? chunk.id,
  });
}
```

---

## ChatMessage 在 `getBufferString` 中的特殊处理

在 `utils.ts` 的 `getBufferString` 中，`generic` 类型消息使用 `ChatMessage.role` 作为前缀，而非固定标签：

```ts
} else if (m.type === "generic") {
  role = (m as ChatMessage).role;  // 直接使用 role 字段
}
```

---

## 已废弃的类型守卫

```ts
/** @deprecated 使用 ChatMessage.isInstance(x) 代替 */
export function isChatMessage(x: BaseMessage): x is ChatMessage {
  return x._getType() === "generic";
}

/** @deprecated 使用 ChatMessageChunk.isInstance(x) 代替 */
export function isChatMessageChunk(x: BaseMessageChunk): x is ChatMessageChunk {
  return x._getType() === "generic";
}
```

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|----------|------|
| `base.ts` | `BaseMessage`、`BaseMessageChunk`、`mergeContent`、`_mergeDicts` |
| `message.ts` | `$InferMessageContent`、`MessageStructure` |
| `utils.ts` | `Constructor`、`mapStoredMessageToChatMessage` 中的 `"generic"` case |
| `transformers.ts` | `_MSG_CHUNK_MAP` 中注册 `generic` 类型；`_switchTypeToMessage` 中检查 `role` 字段 |

注意：在 `mapStoredMessageToChatMessage` 中还原 `ChatMessage` 时，会校验 `role` 是否存在：

```ts
case "generic": {
  if (storedMessage.data.role === undefined) {
    throw new Error("Role must be defined for chat messages");
  }
  return new ChatMessage(storedMessage.data as ChatMessageFields);
}
```
