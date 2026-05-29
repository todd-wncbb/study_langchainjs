# human.ts — 人类消息类

## 概述

`human.ts` 定义了 `HumanMessage` 与 `HumanMessageChunk`，代表对话中用户一侧发出的消息。这是结构最简单的具体消息类，直接继承 `BaseMessage` 与 `BaseMessageChunk` 而不添加任何额外字段。

---

## 接口与类

### `HumanMessageFields<TStructure>`

```ts
export interface HumanMessageFields<
  TStructure extends MessageStructure = MessageStructure,
> extends BaseMessageFields<TStructure, "human"> {}
```

完全复用 `BaseMessageFields`，没有额外字段。

---

### `HumanMessage<TStructure>`

```ts
export class HumanMessage<TStructure extends MessageStructure = MessageStructure>
  extends BaseMessage<TStructure, "human">
{
  static lc_name() { return "HumanMessage"; }
  readonly type = "human" as const;

  constructor(
    fields: $InferMessageContent<TStructure, "human"> | HumanMessageFields<TStructure>
  ) {
    super(fields);
  }

  static isInstance(obj: unknown): obj is HumanMessage {
    return super.isInstance(obj) && obj.type === "human";
  }
}
```

构造函数接受字符串、内容数组或完整的 `HumanMessageFields` 对象，这三种形式均通过 `BaseMessage` 构造函数统一处理。

**示例**：

```ts
// 字符串形式
const msg1 = new HumanMessage("你好！");

// 多模态数组形式
const msg2 = new HumanMessage([
  { type: "text", text: "请描述这张图片：" },
  { type: "image", url: "https://example.com/image.png" },
]);

// 完整字段对象形式
const msg3 = new HumanMessage({
  content: "你好！",
  name: "user_alice",
  id: "msg-001",
});
```

---

### `HumanMessageChunk<TStructure>`

流式场景下的人类消息块。

```ts
export class HumanMessageChunk<TStructure extends MessageStructure = MessageStructure>
  extends BaseMessageChunk<TStructure, "human">
{
  static lc_name() { return "HumanMessageChunk"; }
  readonly type = "human" as const;

  concat(chunk: HumanMessageChunk<TStructure>) {
    const Cls = this.constructor as Constructor<this>;
    return new Cls({
      content: mergeContent(this.content, chunk.content),
      additional_kwargs: _mergeDicts(this.additional_kwargs, chunk.additional_kwargs),
      response_metadata: _mergeDicts(this.response_metadata, chunk.response_metadata),
      id: this.id ?? chunk.id,
    });
  }

  static isInstance(obj: unknown): obj is HumanMessageChunk {
    return super.isInstance(obj) && obj.type === "human";
  }
}
```

`concat` 方法使用 `mergeContent` 合并内容，用 `_mergeDicts` 合并额外字段，并优先保留左侧的 `id`。

---

## 已废弃的类型守卫

```ts
/** @deprecated 使用 HumanMessage.isInstance(x) 代替 */
export function isHumanMessage<TStructure extends MessageStructure>(
  x: BaseMessage
): x is HumanMessage<TStructure> {
  return x.getType() === "human";
}

/** @deprecated 使用 HumanMessageChunk.isInstance(x) 代替 */
export function isHumanMessageChunk<TStructure extends MessageStructure>(
  x: BaseMessageChunk
): x is HumanMessageChunk<TStructure> {
  return x.getType() === "human";
}
```

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|----------|------|
| `base.ts` | `BaseMessage`、`BaseMessageChunk`、`mergeContent`、`_mergeDicts`、`BaseMessageFields` |
| `message.ts` | `$InferMessageContent`、`MessageStructure` |
| `utils.ts` | `Constructor` 类型辅助 |

`HumanMessage` 在以下地方被广泛引用：
- `utils.ts`：`coerceMessageLikeToMessage` 将字符串默认转换为 `HumanMessage`。
- `transformers.ts`：`filterMessages`、`mergeMessageRuns`、`trimMessages` 均处理人类消息。
- `format.ts`：格式化输出中识别 `human` 类型。
