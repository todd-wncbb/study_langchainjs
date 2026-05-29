# function.ts — 函数消息类（已废弃）

## 概述

`function.ts` 定义了 `FunctionMessage` 与 `FunctionMessageChunk`，代表旧版 OpenAI 函数调用（Function Calling）中工具的执行结果。这是 OpenAI 早期 API 的产物，现已被 `ToolMessage` 取代。

**注意**：此文件中的类型在现代代码中已不推荐使用，请优先使用 `ToolMessage`。

---

## 接口与类

### `FunctionMessageFields<TStructure>`

```ts
export interface FunctionMessageFields<
  TStructure extends MessageStructure = MessageStructure,
> extends BaseMessageFields<TStructure, "function"> {
  name: string;  // 函数名（必填）
}
```

相比 `BaseMessageFields`，必须额外提供 `name` 字段（函数名称），对应旧版 OpenAI API 中的 `function_call.name`。

---

### `FunctionMessage<TStructure>`

```ts
export class FunctionMessage<TStructure extends MessageStructure = MessageStructure>
  extends BaseMessage<TStructure, "function">
  implements FunctionMessageFields<TStructure>
{
  static lc_name() { return "FunctionMessage"; }
  readonly type = "function" as const;
  name: string;

  constructor(fields: FunctionMessageFields<TStructure>) {
    super(fields);
    this.name = fields.name;
  }
}
```

注意：`FunctionMessage` 的 `name` 字段是**必填的强制要求**，不像 `BaseMessage.name` 是可选的。在 `mapStoredMessageToChatMessage` 中也有对应的校验：

```ts
case "function":
  if (storedMessage.data.name === undefined) {
    throw new Error("Name must be defined for function messages");
  }
  return new FunctionMessage(storedMessage.data as FunctionMessageFields);
```

---

### `FunctionMessageChunk<TStructure>`

```ts
export class FunctionMessageChunk<TStructure extends MessageStructure = MessageStructure>
  extends BaseMessageChunk<TStructure, "function">
{
  static lc_name() { return "FunctionMessageChunk"; }
  readonly type = "function" as const;

  concat(chunk: FunctionMessageChunk<TStructure>) {
    const Cls = this.constructor as Constructor<this>;
    return new Cls({
      content: mergeContent(this.content, chunk.content),
      additional_kwargs: _mergeDicts(this.additional_kwargs, chunk.additional_kwargs),
      response_metadata: _mergeDicts(this.response_metadata, chunk.response_metadata),
      name: this.name ?? "",   // 保留当前块的 name，不合并
      id: this.id ?? chunk.id,
    });
  }
}
```

`name` 字段在合并时保留左侧的值（`this.name ?? ""`），不进行字符串拼接。

---

## 类型守卫

```ts
export function isFunctionMessage(x: BaseMessage): x is FunctionMessage {
  return x._getType() === "function";
}

export function isFunctionMessageChunk(x: BaseMessageChunk): x is FunctionMessageChunk {
  return x._getType() === "function";
}
```

这两个函数未被标记为 `@deprecated`，但在新代码中应尽量避免使用 `FunctionMessage`。

---

## FunctionMessage vs ToolMessage 对比

| 特征 | `FunctionMessage` | `ToolMessage` |
|------|-------------------|---------------|
| 对应 API | OpenAI 旧版 Function Calling | OpenAI Tool Calling（新版）/ 所有现代 provider |
| 标识字段 | `name`（函数名）| `tool_call_id`（调用 ID）|
| 多工具支持 | 单次调用 | 支持并发多个工具调用 |
| 推荐状态 | 不推荐使用 | 推荐使用 |

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|----------|------|
| `base.ts` | `BaseMessage`、`BaseMessageChunk`、`mergeContent`、`_mergeDicts` |
| `message.ts` | `MessageStructure` |
| `utils.ts` | `Constructor`、`mapStoredMessageToChatMessage` 中处理 `"function"` case |
| `transformers.ts` | `_MSG_CHUNK_MAP` 中注册 `function` 类型；`convertToChunk` 中处理 |
