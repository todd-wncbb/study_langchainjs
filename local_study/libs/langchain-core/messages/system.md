# system.ts — 系统消息类

## 概述

`system.ts` 定义了 `SystemMessage` 与 `SystemMessageChunk`，代表对话中的系统指令（即 system prompt）。`SystemMessage` 相较于 `HumanMessage` 额外实现了一个便利的 `concat` 方法，支持将字符串或另一个 `SystemMessage` 直接追加到当前内容。

---

## 接口与类

### `SystemMessageFields<TStructure>`

```ts
export interface SystemMessageFields<
  TStructure extends MessageStructure = MessageStructure,
> extends BaseMessageFields<TStructure, "system"> {}
```

与 `HumanMessageFields` 相同，无额外字段。

---

### `SystemMessage<TStructure>`

```ts
export class SystemMessage<TStructure extends MessageStructure = MessageStructure>
  extends BaseMessage<TStructure, "system">
{
  static lc_name() { return "SystemMessage"; }
  readonly type = "system" as const;
}
```

#### `concat` 方法

`SystemMessage` 提供了 `HumanMessage` 没有的便利 `concat` 方法（注意这不是实现流式合并协议的 `concat`，而是针对 `SystemMessage` 的特殊语法糖）：

```ts
concat(chunk: string | SystemMessage) {
  // 追加字符串
  if (typeof chunk === "string") {
    return new SystemMessage({
      content: mergeContent(this.content, chunk),
      additional_kwargs: this.additional_kwargs,
      response_metadata: this.response_metadata,
      id: this.id,
      name: this.name,
    } as SystemMessageFields<TStructure>);
  }

  // 追加另一个 SystemMessage
  if (SystemMessage.isInstance(chunk)) {
    return new SystemMessage({
      content: mergeContent(this.content, chunk.content),
      additional_kwargs: {
        ...this.additional_kwargs,
        ...chunk.additional_kwargs,
      },
      response_metadata: {
        ...this.response_metadata,
        ...chunk.response_metadata,
      },
      id: this.id ?? chunk.id,
      name: this.name ?? chunk.name,
    } as SystemMessageFields<TStructure>);
  }

  throw new Error("Unexpected chunk type for system message");
}
```

与其他消息类型的 `concat` 不同，这里的 `additional_kwargs` 和 `response_metadata` 使用浅合并（展开运算符），而非递归的 `_mergeDicts`。

**使用示例**：

```ts
const sysPrompt = new SystemMessage("你是一个有用的助手。");
const extended = sysPrompt.concat("\n请始终用中文回答。");
// extended.content = "你是一个有用的助手。\n请始终用中文回答。"
```

---

### `SystemMessageChunk<TStructure>`

流式场景下的系统消息块，实现标准的 `concat` 合并协议：

```ts
concat(chunk: SystemMessageChunk<TStructure>) {
  const Cls = this.constructor as Constructor<this>;
  return new Cls({
    content: mergeContent(this.content, chunk.content),
    additional_kwargs: _mergeDicts(this.additional_kwargs, chunk.additional_kwargs),
    response_metadata: _mergeDicts(this.response_metadata, chunk.response_metadata),
    id: this.id ?? chunk.id,
  });
}
```

---

## 特殊用途：developer 角色

在 `utils.ts` 的 `_constructMessageFromParams` 中，`"developer"` 类型消息被转换为 `SystemMessage`，并在 `additional_kwargs` 中附加标记：

```ts
// 来自 utils.ts
else if (type === "developer") {
  return new SystemMessage({
    ...rest,
    additional_kwargs: {
      ...rest.additional_kwargs,
      __openai_role__: "developer",
    },
  });
}
```

这是 OpenAI o1/o3 系列模型中 "developer" 角色的 LangChain 内部表示方式。

---

## 已废弃的类型守卫

```ts
/** @deprecated 使用 SystemMessage.isInstance(x) 代替 */
export function isSystemMessage<TStructure>(x: BaseMessage): x is SystemMessage<TStructure> {
  return x._getType() === "system";
}

/** @deprecated 使用 SystemMessageChunk.isInstance(x) 代替 */
export function isSystemMessageChunk<TStructure>(x: BaseMessageChunk): x is SystemMessageChunk<TStructure> {
  return x._getType() === "system";
}
```

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|----------|------|
| `base.ts` | `BaseMessage`、`BaseMessageChunk`、`mergeContent`、`_mergeDicts`、`BaseMessageFields` |
| `message.ts` | `$InferMessageContent`、`MessageStructure` |
| `utils.ts` | `Constructor` 类型辅助 |

`SystemMessage` 在以下地方被引用：
- `utils.ts`：`mapStoredMessageToChatMessage` 中的 `"system"` case。
- `transformers.ts`：`trimMessages` 中的 `includeSystem` 选项专门处理索引 0 处的系统消息。
- `format.ts`：格式化输出中识别 `system` 类型。
