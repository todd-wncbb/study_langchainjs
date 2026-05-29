# metadata.ts — 消息元数据类型

## 概述

`metadata.ts` 定义了与消息元数据相关的类型：`ResponseMetadata`（响应元数据）和 `UsageMetadata`（token 用量统计），以及对应的合并函数。这些类型主要用于 `AIMessage` 的 `response_metadata` 和 `usage_metadata` 字段。

---

## `ResponseMetadata`

```ts
export type ResponseMetadata = {
  model_provider?: string;       // 模型提供商（如 "openai"、"anthropic"）
  model_name?: string;           // 模型名称（如 "gpt-4o"）
  output_version?: MessageOutputVersion;  // 内容格式版本（"v0" 或 "v1"）
  [key: string]: unknown;        // 允许任意扩展字段
};
```

`model_provider` 字段至关重要：`AIMessage.contentBlocks` getter 根据此字段选择专用的内容翻译器（见 `ai.ts`）。

### `mergeResponseMetadata(a?, b?)`

```ts
export function mergeResponseMetadata(
  a?: ResponseMetadata,
  b?: ResponseMetadata
): ResponseMetadata {
  const output: ResponseMetadata = _mergeDicts(a, b) ?? {};
  return output;
}
```

使用 `_mergeDicts` 进行合并（字符串拼接，数字累加），用于 `AIMessageChunk.concat`。

---

## 用量元数据类型体系

### `ModalitiesTokenDetails`

各模态 token 数的细分统计：

```ts
export type ModalitiesTokenDetails = {
  text?: number;      // 文本 token 数
  image?: number;     // 图片 token 数
  audio?: number;     // 音频 token 数
  video?: number;     // 视频 token 数
  document?: number;  // 文档（如 PDF）token 数
};
```

### `InputTokenDetails`

输入 token 的详细拆分（继承 `ModalitiesTokenDetails`）：

```ts
export type InputTokenDetails = ModalitiesTokenDetails & {
  cache_read?: number;      // 缓存命中读取的 token 数（Anthropic prompt caching）
  cache_creation?: number;  // 因缓存未命中而写入缓存的 token 数
};
```

### `OutputTokenDetails`

输出 token 的详细拆分（继承 `ModalitiesTokenDetails`）：

```ts
export type OutputTokenDetails = ModalitiesTokenDetails & {
  reasoning?: number;  // 推理链 token 数（如 OpenAI o1 系列的 chain-of-thought）
};
```

### `UsageMetadata`

顶层用量统计：

```ts
export type UsageMetadata = {
  input_tokens: number;   // 输入 token 总数
  output_tokens: number;  // 输出 token 总数
  total_tokens: number;   // 总 token 数（input + output）
  input_token_details?: InputTokenDetails;
  output_token_details?: OutputTokenDetails;
};
```

---

## 合并函数

### `mergeUsageMetadata(a?, b?)`

将两段用量元数据相加，用于流式场景下累加各块的 token 数：

```ts
export function mergeUsageMetadata(a?: UsageMetadata, b?: UsageMetadata): UsageMetadata {
  return {
    input_tokens:  (a?.input_tokens ?? 0) + (b?.input_tokens ?? 0),
    output_tokens: (a?.output_tokens ?? 0) + (b?.output_tokens ?? 0),
    total_tokens:  (a?.total_tokens ?? 0) + (b?.total_tokens ?? 0),
    input_token_details: mergeInputTokenDetails(a?.input_token_details, b?.input_token_details),
    output_token_details: mergeOutputTokenDetails(a?.output_token_details, b?.output_token_details),
  };
}
```

内部的 `mergeInputTokenDetails`、`mergeOutputTokenDetails`、`mergeModalitiesTokenDetails` 均对各字段执行加法（仅在至少一方有值时才输出该字段）。

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|----------|------|
| `base.ts` | `_mergeDicts`（`mergeResponseMetadata` 的实现基础）|
| `message.ts` | `MessageOutputVersion`（`ResponseMetadata.output_version` 的类型）|

`metadata.ts` 被以下文件导入：
- `ai.ts`：`AIMessage`/`AIMessageChunk` 的 `usage_metadata` 类型；`AIMessageChunk.concat` 中调用 `mergeUsageMetadata` 和 `mergeResponseMetadata`。
- `message.ts`：`StandardMessageStructure` 中 `ai.usage_metadata` 的类型定义引用了 `UsageMetadata`；`ai.response_metadata` 引用了 `ResponseMetadata`。
