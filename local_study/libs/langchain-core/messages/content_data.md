# content/data.ts — 旧版数据内容块（已废弃）

## 概述

`content/data.ts` 定义了旧版的多模态数据内容块格式（`Data` 命名空间），以及配套的工具函数。**该文件中的所有类型和函数均已标记为 `@deprecated`**，新代码应使用 `content/multimodal.ts` 中的 `ContentBlock.Multimodal.Data`。

文件中还保留了若干实用工具函数（`parseMimeType`、`parseBase64DataUrl` 等），这些函数虽然也被废弃，但在旧版 provider adapter 代码中仍被广泛使用。

---

## 旧版类型（已废弃）

### `Data.DataContentBlock`

旧版多模态数据块的基础联合类型，通过 `source_type` 区分数据来源：

```ts
// @deprecated 使用 ContentBlock.Multimodal.Data 代替
type DataContentBlock =
  | URLContentBlock      // source_type: "url"
  | Base64ContentBlock   // source_type: "base64"
  | PlainTextContentBlock // source_type: "text"
  | IDContentBlock;      // source_type: "id"
```

| 类型 | `source_type` | 数据字段 |
|------|--------------|---------|
| `URLContentBlock` | `"url"` | `url: string` |
| `Base64ContentBlock` | `"base64"` | `data: string` |
| `PlainTextContentBlock` | `"text"` | `text: string` |
| `IDContentBlock` | `"id"` | `id: string` |

### `MessageContentText` / `MessageContentImageUrl`

```ts
// @deprecated 使用 ContentBlock.Multimodal.Data 代替
type MessageContentText = { type: "text"; text: string };

// @deprecated 使用 ContentBlock.Multimodal.Data 代替
type MessageContentImageUrl = {
  type: "image_url";
  image_url: string | { url: string; detail?: "auto" | "low" | "high" };
};
```

OpenAI Chat Completions 旧式输入格式，会被 `convertToV1FromChatCompletionsInput` 转换为标准格式。

---

## 类型守卫函数（已废弃）

```ts
// @deprecated
export function isDataContentBlock(content_block: object): content_block is Data.DataContentBlock
// 检查是否为旧版数据块（含 source_type 字段）

export function isURLContentBlock(...)
export function isBase64ContentBlock(...)
export function isPlainTextContentBlock(...)
export function isIDContentBlock(...)
```

`isDataContentBlock` 仍被 `base.ts` 的 `mergeContent` 函数使用，用于处理旧格式的兼容性路径。

---

## 工具函数（已废弃）

### `convertToOpenAIImageBlock(content_block)`

将旧版 URL/Base64 图片块转换为 OpenAI `image_url` 格式：

```ts
// @deprecated
export function convertToOpenAIImageBlock(block: URLContentBlock | Base64ContentBlock) {
  if (block.source_type === "url") {
    return { type: "image_url", image_url: { url: block.url } };
  }
  if (block.source_type === "base64") {
    return {
      type: "image_url",
      image_url: { url: `data:${block.mime_type};base64,${block.data}` }
    };
  }
}
```

### `parseMimeType(mime_type)`

解析 MIME 类型字符串为结构化对象：

```ts
// @deprecated
export function parseMimeType(mime_type: string): {
  type: string;
  subtype: string;
  parameters: Record<string, string>;
}
// parseMimeType("text/html; charset=utf-8")
// => { type: "text", subtype: "html", parameters: { charset: "utf-8" } }
```

### `parseBase64DataUrl({ dataUrl, asTypedArray? })`

解析 `data:image/png;base64,...` 格式的 URL：

```ts
// @deprecated
export function parseBase64DataUrl({ dataUrl, asTypedArray }):
  | { data: string; mime_type: string }
  | { data: Uint8Array; mime_type: string }
  | undefined
```

### `StandardContentBlockConverter<Formats>`

用于 provider adapter 的转换接口（已废弃，使用 block translator 模式代替）：

```ts
// @deprecated
export interface StandardContentBlockConverter<Formats extends Partial<ProviderFormatTypes>> {
  providerName: string;
  fromStandardImageBlock?(block: Data.StandardImageBlock): Formats["image"];
  fromStandardAudioBlock?(block: Data.StandardAudioBlock): Formats["audio"];
  fromStandardFileBlock?(block: Data.StandardFileBlock): Formats["file"];
  fromStandardTextBlock?(block: Data.StandardTextBlock): Formats["text"];
}
```

---

## 兼容性路径

尽管已废弃，`base.ts` 中仍通过 `block_translators/data.ts`（`convertToV1FromDataContent`）对旧格式进行支持：

```ts
// base.ts contentBlocks getter 中的管道步骤
const parsingSteps = [
  convertToV1FromDataContent,          // 处理旧 Data.DataContentBlock 格式
  convertToV1FromChatCompletionsInput, // 处理 OpenAI 格式
  convertToV1FromAnthropicInput,       // 处理 Anthropic 格式
];
```

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|---------|------|
| `content/base.ts` | `BaseContentBlock`（`Data.BaseDataContentBlock` 扩展它）|
| `block_translators/data.ts` | 将 `Data.DataContentBlock` 转换为 v1 标准格式 |
| `base.ts` | `mergeContent` 中调用 `isDataContentBlock` 检测旧格式 |
