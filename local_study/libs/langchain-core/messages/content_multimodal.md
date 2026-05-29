# content/multimodal.ts — 多模态内容块

## 概述

`content/multimodal.ts` 定义了 `Multimodal` 命名空间，包含图片、视频、音频、纯文本文件和通用文件五种多模态内容块类型。这是当前推荐的多模态数据表示方式（替代 `content/data.ts` 中已废弃的旧格式）。

---

## 数据记录类型

多模态内容的数据载体有三种互斥形式：

### `DataRecordFileId`

```ts
type DataRecordFileId = BaseDataRecord & {
  fileId: string;    // provider 文件 API 生成的文件 ID
  url?: never;
  data?: never;
};
```

通过 provider 的文件服务（如 OpenAI Files API）上传后引用。

### `DataRecordUrl`

```ts
type DataRecordUrl = BaseDataRecord & {
  fileId?: never;
  url: string;       // 文件的 HTTP URL
  data?: never;
};
```

通过 URL 引用远程资源。

### `DataRecordBase64`

```ts
type DataRecordBase64 = BaseDataRecord & {
  fileId?: never;
  url?: never;
  mimeType: string;              // 必填 MIME 类型（如 "image/png"）
  data: string | Uint8Array;    // Base64 编码字符串或二进制数据
};
```

内联二进制数据，`mimeType` 为必填项。

三者通过 `never` 类型确保互斥（TypeScript 判别联合），避免同时出现多种数据源。

```ts
type DataRecord = DataRecordFileId | DataRecordUrl | DataRecordBase64;
```

---

## `Multimodal.Data<TMetadata>` — 多模态数据基础类型

```ts
export type Data<TMetadata = Record<string, unknown>> = BaseContentBlock &
  DataRecord & {
    mimeType?: string;
    metadata?: TMetadata;   // 可选元数据（如宽高、时长等）
    id?: string;
  };
```

继承 `BaseContentBlock` 和 `DataRecord`（三选一的数据记录）。

---

## 具体多模态块类型

### `Multimodal.Image`

```ts
export type Image = Data & {
  readonly type: "image";
};
```

图片内容块（JPEG、PNG、GIF、WebP 等）。

### `Multimodal.Video`

```ts
export type Video = Data & {
  readonly type: "video";
};
```

视频内容块。

### `Multimodal.Audio`

```ts
export type Audio = Data & {
  readonly type: "audio";
};
```

音频内容块（MP3、WAV、PCM 等）。

### `Multimodal.PlainText`

```ts
export type PlainText = Data & {
  readonly type: "text-plain";
  text?: string;      // 可选纯文本内容（若已内联）
  title?: string;     // 文件标题
  context?: string;   // 上下文描述
};
```

纯文本文件块（如 `.txt`、`.md` 等文档），区别于 `ContentBlock.Text`（单纯的文本字符串）。

### `Multimodal.File`

```ts
export type File = Data & {
  readonly type: "file";
};
```

通用文件块，适用于 PDF、DOCX 等没有专用类型的文件格式。

### `Multimodal.Standard`

```ts
export type Standard = Image | Video | Audio | PlainText | File;
```

所有标准多模态块的联合类型。

---

## `KNOWN_BLOCK_TYPES` 常量

```ts
export const KNOWN_BLOCK_TYPES = [
  "image",
  "video",
  "audio",
  "text-plain",
  "file",
];
```

用于在 block translator 中识别哪些类型属于多模态块。

---

## 使用示例

```ts
// URL 图片
const imageBlock: ContentBlock.Multimodal.Image = {
  type: "image",
  url: "https://example.com/photo.jpg",
  mimeType: "image/jpeg",
};

// Base64 音频
const audioBlock: ContentBlock.Multimodal.Audio = {
  type: "audio",
  data: "UklGRiQAAABXQVZFZm10...",
  mimeType: "audio/wav",
};

// 通过文件 ID 引用的 PDF
const fileBlock: ContentBlock.Multimodal.File = {
  type: "file",
  fileId: "file-abc123",
  mimeType: "application/pdf",
};
```

---

## 与旧格式的对比

| 旧格式（已废弃，`data.ts`）| 新格式（推荐，`multimodal.ts`）|
|--------------------------|-------------------------------|
| `{ type: "image", source_type: "url", url: "..." }` | `{ type: "image", url: "..." }` |
| `{ type: "image", source_type: "base64", data: "...", mime_type: "..." }` | `{ type: "image", data: "...", mimeType: "..." }` |
| `{ type: "image", source_type: "id", id: "..." }` | `{ type: "image", fileId: "..." }` |

主要变化：
- `source_type` 字段被移除，改为靠字段存在性区分（`url`/`data`/`fileId` 三选一）。
- `mime_type` 重命名为 `mimeType`（驼峰命名）。
- 文件 ID 字段从 `id` 重命名为 `fileId`，避免与 `BaseContentBlock.id` 冲突。

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|---------|------|
| `content/base.ts` | `BaseContentBlock` 基础接口 |

`Multimodal.Standard` 是 `ContentBlock.Standard`（`content/index.ts`）的组成部分之一。
Block translators 将 provider 格式（Anthropic `source.base64`、OpenAI `image_url` 等）转换为 `Multimodal.Image`/`Multimodal.File` 等标准格式。
