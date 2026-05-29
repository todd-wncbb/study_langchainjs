# language_models/utils.ts — 语言模型内部工具函数

## 文件概述

`utils.ts` 提供了两个内部工具，供 `chat_models.ts` 使用。文件极小，但承担了两个重要职责：即时调用表达式（IIFE）和消息内容格式转换。

---

## `iife<T>(fn: () => T): T`

```typescript
export const iife = <T>(fn: () => T): T => fn();
```

IIFE（Immediately Invoked Function Expression）辅助函数。在 TypeScript 中，类字段初始化时不能直接使用复杂表达式，通过 `iife` 可以内联执行初始化逻辑：

```typescript
// BaseChatModel 构造器中的使用
this.outputVersion = iife(() => {
  const outputVersion = fields.outputVersion ?? getEnvironmentVariable("LC_OUTPUT_VERSION");
  if (outputVersion && ["v0", "v1"].includes(outputVersion)) {
    return outputVersion as "v0" | "v1";
  }
  return "v0";
});
```

---

## `castStandardMessageContent<T extends BaseMessage>(message: T): T`

```typescript
function castStandardMessageContent<T extends BaseMessage>(message: T) {
  const Cls = message.constructor as Constructor<T>;
  return new Cls({
    ...message,
    content: message.contentBlocks,  // 使用标准化内容块替换原始内容
    response_metadata: {
      ...message.response_metadata,
      output_version: "v1",
    },
  });
}
```

**用途**：将消息从 v0 格式（provider 特定格式）转换为 v1 格式（标准化格式）。

`.contentBlocks` 是 `BaseMessage` 上的 getter，它懒解析 `content` 字段（provider 特定格式）为标准化的 `ContentBlock[]`。`castStandardMessageContent` 会将解析结果写回 `content`，并标记 `output_version: "v1"`。

使用场景：当 `outputVersion === "v1"` 时，`BaseChatModel._generateUncached` 对每个生成的消息调用此函数。

---

## 与其他文件的关系

| 文件 | 关系 |
|------|------|
| `language_models/chat_models.ts` | `iife` 用于 outputVersion 初始化；`castStandardMessageContent` 用于 v1 转换 |
| `messages/base.ts` | `BaseMessage.contentBlocks` getter |
