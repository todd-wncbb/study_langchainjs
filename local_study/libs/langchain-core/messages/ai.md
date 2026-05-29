# ai.ts — AI 消息类

## 概述

`ai.ts` 定义了 `AIMessage` 与 `AIMessageChunk` 两个类，代表语言模型生成的回复消息。`AIMessage` 是完整的 AI 响应，`AIMessageChunk` 是流式场景下的单个增量块。

两者都支持 **工具调用**（`tool_calls`）、**用量元数据**（`usage_metadata`）以及通过 `contentBlocks` getter 对内容的标准化访问。

---

## 接口定义

### `AIMessageFields<TStructure>`

```ts
export interface AIMessageFields<TStructure extends MessageStructure = MessageStructure>
  extends BaseMessageFields<TStructure, "ai"> {
  tool_calls?: $InferToolCalls<TStructure>[];
  invalid_tool_calls?: InvalidToolCall[];
  usage_metadata?: $InferMessageProperty<TStructure, "ai", "usage_metadata">;
}
```

- `tool_calls`：解析成功的工具调用列表（结构化对象）。
- `invalid_tool_calls`：解析失败的工具调用（原始 JSON 字符串 + 错误信息）。
- `usage_metadata`：token 使用量统计（见 `metadata.ts`）。

### `AIMessageChunkFields<TStructure>`

在 `AIMessageFields` 基础上增加：

```ts
export type AIMessageChunkFields<TStructure> = AIMessageFields<TStructure> & {
  tool_call_chunks?: ToolCallChunk[];
};
```

`tool_call_chunks` 是流式场景下尚未完整的工具调用片段（包含 `index` 和部分 JSON 字符串 `args`）。

---

## 核心类分析

### `AIMessage<TStructure>`

```ts
export class AIMessage<TStructure extends MessageStructure = MessageStructure>
  extends BaseMessage<TStructure, "ai">
  implements AIMessageFields<TStructure>
{
  readonly type = "ai" as const;
  tool_calls?: $InferToolCalls<TStructure>[] = [];
  invalid_tool_calls?: InvalidToolCall[] = [];
  usage_metadata?: AIMessageFields<TStructure>["usage_metadata"];
}
```

#### 构造逻辑

构造函数承担了大量的初始化协调工作：

1. **字符串/数组内容**：包装为 `{ content, tool_calls: [], invalid_tool_calls: [] }`。
2. **从 `additional_kwargs.tool_calls` 迁移**：若 `tool_calls` 字段为空但 `additional_kwargs.tool_calls` 存在（旧格式），调用 `defaultToolCallParser` 解析并发出迁移警告。
3. **v1 格式检测**：若 `response_metadata.output_version === "v1"`，将 `content` 重新赋值给 `contentBlocks`，清空 `content`，以走新路径。
4. **`contentBlocks` 与 `tool_calls` 双向同步**：
   - 若 `contentBlocks` 中有 `tool_call` 类型但 `tool_calls` 中没有 → 追加到 `tool_calls`。
   - 若 `tool_calls` 中有但 `contentBlocks` 中没有 → 追加到 `contentBlocks`。

这一同步机制保证了两个字段在任何输入情况下都保持一致。

#### `contentBlocks` getter（重写 `BaseMessage`）

```ts
get contentBlocks(): Array<ContentBlock.Standard> {
  // 路径1: output_version === "v1" → content 已是标准格式，直接返回
  if (this.response_metadata?.output_version === "v1") {
    return this.content as Array<ContentBlock.Standard>;
  }

  // 路径2: 有 model_provider → 使用专用 translator
  if (this.response_metadata?.model_provider) {
    const translator = getTranslator(this.response_metadata.model_provider);
    if (translator) {
      return translator.translateContent(this as AIMessage);
    }
  }

  // 路径3: 通用 BaseMessage 解析（管道式 translator）
  const blocks = super.contentBlocks;

  // 最后补充 tool_calls 中尚未在 blocks 中出现的工具调用
  if (this.tool_calls) {
    const missingToolCalls = this.tool_calls.filter(
      (block) => !blocks.some((b) => b.id === block.id && b.name === block.name)
    );
    blocks.push(...missingToolCalls.map((block) => ({
      type: "tool_call" as const,
      id: block.id,
      name: block.name,
      args: block.args,
    })));
  }
  return blocks;
}
```

**三条路径的优先级**：
1. v1 格式 → 最快路径，无需转换。
2. 指定 `model_provider` → 由专用翻译器处理（Anthropic/OpenAI 等）。
3. 通用兜底路径 → 调用 `BaseMessage.contentBlocks` 管道式解析。

---

### `AIMessageChunk<TStructure>`

流式响应的增量块，除 `AIMessage` 的字段外，增加 `tool_call_chunks` 用于收集尚未完整的工具调用片段。

#### 构造逻辑

当 `tool_call_chunks` 非空时，自动调用 `collapseToolCallChunks` 将片段组装为完整的 `tool_calls` 和 `invalid_tool_calls`。

#### `concat(chunk)` 方法

将两个 `AIMessageChunk` 合并为一个新的块：

```ts
concat(chunk: AIMessageChunk<TStructure>) {
  const combinedFields: AIMessageChunkFields = {
    content: mergeContent(this.content, chunk.content),
    additional_kwargs: _mergeDicts(this.additional_kwargs, chunk.additional_kwargs),
    response_metadata: mergeResponseMetadata(this.response_metadata, chunk.response_metadata),
    tool_call_chunks: [],
    tool_calls: [],
    id: this.id ?? chunk.id,
  };

  // 合并 tool_call_chunks（按 index/id 配对）
  if (this.tool_call_chunks !== undefined || chunk.tool_call_chunks !== undefined) {
    const rawToolCalls = _mergeLists(
      this.tool_call_chunks as ContentBlock.Tools.ToolCallChunk[],
      chunk.tool_call_chunks as ContentBlock.Tools.ToolCallChunk[]
    );
    if (rawToolCalls?.length > 0) {
      combinedFields.tool_call_chunks = rawToolCalls as ToolCallChunk[];
    }
  }

  // 合并 tool_calls
  if (this.tool_calls !== undefined || chunk.tool_calls !== undefined) {
    const rawToolCalls = _mergeLists(this.tool_calls, chunk.tool_calls);
    if (rawToolCalls?.length > 0) {
      combinedFields.tool_calls = rawToolCalls;
    }
  }

  // 合并 usage_metadata（累加 token 数）
  if (this.usage_metadata !== undefined || chunk.usage_metadata !== undefined) {
    combinedFields.usage_metadata = mergeUsageMetadata(
      this.usage_metadata, chunk.usage_metadata
    );
  }

  const Cls = this.constructor as Constructor<this>;
  return new Cls(combinedFields);
}
```

注意：`usage_metadata` 的合并使用 `mergeUsageMetadata`（各字段相加），而 `response_metadata` 使用 `mergeResponseMetadata`（后者覆盖前者）。

---

## 类型守卫函数

```ts
// 新式（推荐）
AIMessage.isInstance(obj)       // 检查是否为 AIMessage
AIMessageChunk.isInstance(obj)  // 检查是否为 AIMessageChunk

// 旧式（已废弃）
isAIMessage(x)
isAIMessageChunk(x)
```

新式守卫可保留泛型 `TStructure` 信息：

```ts
static isInstance<T extends MessageStructure>(
  obj: BaseMessage<T>
): obj is BaseMessage<T> & AIMessage<T>;
```

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|----------|------|
| `base.ts` | `BaseMessage`、`BaseMessageChunk`、`mergeContent`、`_mergeDicts`、`_mergeLists` |
| `tool.ts` | `InvalidToolCall`、`ToolCallChunk`、`defaultToolCallParser` |
| `utils.ts` | `collapseToolCallChunks`、`Constructor` |
| `metadata.ts` | `mergeResponseMetadata`、`mergeUsageMetadata` |
| `message.ts` | `$InferMessageContent`、`$InferToolCalls`、`$InferMessageProperty`、`MessageStructure` |
| `block_translators/index.ts` | `getTranslator`（按 `model_provider` 查找翻译器） |
| `content/index.ts` | `ContentBlock` 类型 |
