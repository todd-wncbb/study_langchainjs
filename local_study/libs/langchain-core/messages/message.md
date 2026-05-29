# message.ts — 消息类型系统核心

## 概述

`message.ts` 是整个 messages 模块的**类型系统核心**，定义了消息的泛型结构框架（`MessageStructure`）、`Message` 接口，以及一系列强大的 TypeScript 条件类型工具（`$InferMessageContent`、`$InferToolCalls` 等）。

这个文件主要是**类型层面**的基础设施，几乎不包含运行时逻辑（只有 `isMessage` 函数）。通过泛型参数 `TStructure`，整个消息类型系统可以在编译时提供精确的类型检查。

---

## 核心枚举与基本类型

### `MessageType`

```ts
export type MessageType =
  | "ai"
  | "human"
  | "tool"
  | "system"
  | (string & NonNullable<unknown>);
```

允许预定义的类型以及任意自定义字符串（但不允许 `null` 或 `undefined`）。

### `MessageOutputVersion`

```ts
export type MessageOutputVersion = "v0" | "v1";
```

控制 `content` 字段的格式：
- `"v0"`：兼容旧格式，`content` 为 `string | Array<ContentBlock>`。
- `"v1"`：新的标准格式，`content` 为 `Array<ContentBlock.Standard>`（强类型）。

---

## 工具定义类型

### `MessageToolDefinition<TInput, TOutput>`

```ts
export interface MessageToolDefinition<TInput = unknown, TOutput = unknown> {
  input: TInput;
  output: TOutput;
}
```

### `MessageToolSet`

```ts
export interface MessageToolSet {
  [key: string]: MessageToolDefinition;
}
```

这两个接口用于在 `MessageStructure` 中描述可用工具的类型签名，从而使工具调用参数获得精确的类型推断。

---

## `MessageStructure` — 消息结构核心接口

```ts
export interface MessageStructure<TTools extends MessageToolSet = MessageToolSet> {
  readonly outputVersion?: MessageOutputVersion;
  readonly tools?: TTools;
  readonly content?: Partial<{
    [key in MessageType]: ContentBlock;
  }>;
  readonly properties?: Partial<{
    [key in MessageType]: Record<string, unknown>;
  }>;
}
```

四个可选字段的作用：

| 字段 | 作用 |
|------|------|
| `outputVersion` | 指定内容格式版本，影响 `$InferMessageContent` 的推断结果 |
| `tools` | 定义可用工具及其输入/输出类型，影响 `$InferToolCalls` 和 `$InferToolOutputs` |
| `content` | 为每种消息角色定义允许的内容 block 类型 |
| `properties` | 为每种消息角色附加额外的属性类型（如 `response_metadata`、`usage_metadata`）|

### `StandardMessageStructure`

系统的默认消息结构，当 `TStructure` 未指定时使用：

```ts
export interface StandardMessageStructure extends MessageStructure {
  content: {
    ai: ContentBlock.Text;
    human: ContentBlock.Text;
    system: ContentBlock.Text;
    tool: ContentBlock.Text;
  };
  properties: {
    ai: {
      response_metadata: ResponseMetadata;
      usage_metadata: UsageMetadata;
    };
    human: { response_metadata: Record<string, unknown> };
    system: { response_metadata: Record<string, unknown> };
    tool: { response_metadata: Record<string, unknown> };
  };
}
```

---

## 类型推导工具

### `$InferMessageContent<TStructure, TRole>`

最核心的推导类型，根据结构和角色推断 `content` 字段的类型：

```ts
export type $InferMessageContent<TStructure, TRole> =
  TRole extends "tool"
    ? $InferToolOutputs<TStructure> extends infer TOutput
      ? [TOutput] extends [never] ? string | Array<ContentBlock | ContentBlock.Text>
        : [unknown] extends [TOutput] ? string | Array<ContentBlock | ContentBlock.Text>
        : TOutput | string | Array<ContentBlock | ContentBlock.Text>
      : string | Array<ContentBlock | ContentBlock.Text>
    : TStructure["outputVersion"] extends "v1"
      ? Array<$InferMessageContentBlocks<TStructure, TRole>>  // v1: 强类型数组
      : string | Array<ContentBlock | ContentBlock.Text>;      // v0: 宽松联合类型
```

简化理解：
- `tool` 角色：可能是工具的输出类型或通用字符串/数组。
- `outputVersion === "v1"` 且非 tool：精确的 block 类型数组。
- 其他情况（v0 或未指定）：宽松的 `string | Array<ContentBlock>` 联合类型。

### `$InferToolCalls<TStructure>`

推断 `AIMessage.tool_calls` 的元素类型，有工具定义时类型精确：

```ts
// 有工具定义时：
type Calls = $InferToolCalls<MyStructure>;
// 推断为联合类型：
// | { type?: "tool_call"; id?: string; name: "calculator"; args: { a: number, b: number } }
// | { type?: "tool_call"; id?: string; name: "search"; args: { query: string } }

// 无工具定义时（默认）：
// { type?: "tool_call"; id?: string; name: string; args: Record<string, any> }
```

### `$InferToolOutputs<TStructure>`

从工具定义推断工具的输出类型，用于 `ToolMessage.content` 的类型推断。

### `$InferMessageContentBlocks<TStructure, TRole>`

推断特定角色的具体 content block 类型（`v1` 格式专用）。若结构中定义了 tool，会将工具调用 block 类型合并进来。

### `$InferMessageProperty<TStructure, TRole, K>`

推断特定消息角色的某个属性类型：

```ts
type AIUsage = $InferMessageProperty<MyStructure, "ai", "usage_metadata">;
// = UsageMetadata（如果在结构中定义了）
```

### `$InferResponseMetadata<TStructure, TRole>`

推断 `response_metadata` 类型（是 `$InferMessageProperty` 的特化版本）。

---

## 结构合并类型

### `$MergeMessageStructure<T, U>`

合并两个消息结构，U 优先于 T：

```ts
export type $MergeMessageStructure<T, U> = {
  outputVersion: $MergeOutputVersion<T["outputVersion"], U["outputVersion"]>;
  tools: $MergeObjects<T["tools"], U["tools"]>;
  content: $MergeContentDefinition<T["content"], U["content"]>;
  properties: $MergeObjects<T["properties"], U["properties"]>;
};
```

用例：将自定义结构与 `StandardMessageStructure` 合并，确保自定义结构包含所有标准字段。

### `$NormalizedMessageStructure<T>`

```ts
export type $NormalizedMessageStructure<T extends MessageStructure> =
  T extends StandardMessageStructure
    ? T
    : $MergeMessageStructure<StandardMessageStructure, T>;
```

确保任何自定义结构都继承标准结构的字段（如 `response_metadata`、`usage_metadata`）。

---

## `Message<TStructure, TRole>` 接口

```ts
export interface Message<
  TStructure extends MessageStructure = StandardMessageStructure,
  TRole extends MessageType = MessageType,
> {
  readonly type: TRole;
  id?: string;
  name?: string;
  content: $InferMessageContent<TStructure, TRole>;
  response_metadata?: Partial<$InferResponseMetadata<TStructure, TRole>>;
}
```

`BaseMessage` 实现了此接口，泛型参数透传保证类型安全。

### `isMessage(message)` 类型守卫

```ts
export function isMessage(message: unknown): message is Message {
  return (
    typeof message === "object" &&
    message !== null &&
    "type" in message &&
    "content" in message &&
    (typeof message.content === "string" || Array.isArray(message.content))
  );
}
```

---

## 与其他文件的关系

`message.ts` 是被引用最广泛的类型文件：

| 引用文件 | 使用的类型 |
|---------|-----------|
| `base.ts` | `MessageStructure`、`MessageType`、`Message`、`isMessage`、`$InferMessageContent`、`$InferResponseMetadata` |
| `ai.ts` | `$InferMessageContent`、`$InferToolCalls`、`$InferMessageProperty`、`MessageStructure` |
| `tool.ts`、`human.ts`、`system.ts`、`chat.ts`、`function.ts`、`modifier.ts` | `MessageStructure`、`$InferMessageContent` |
| `metadata.ts` | `MessageOutputVersion` |
| `content/index.ts` | 被 `content` 字段的 block 类型引用 |
