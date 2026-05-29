# output_parsers/bytes.ts 代码解释

## 概述

`bytes.ts` 定义了 `BytesOutputParser`，一个极简的输出解析器，将 LLM 的文本输出编码为 `Uint8Array`（字节数组）。它主要用于需要将 LLM 输出以二进制形式传输或存储的场景。

## 核心类分析

### `BytesOutputParser`

```typescript
export class BytesOutputParser extends BaseTransformOutputParser<Uint8Array>
```

**继承关系**：继承自 `BaseTransformOutputParser<Uint8Array>`，输出类型为 `Uint8Array`（字节数组），支持流式处理。

**序列化标识**：
- `static lc_name() { return "BytesOutputParser"; }`
- `lc_namespace = ["langchain_core", "output_parsers", "bytes"]`
- `lc_serializable = true`

### 属性

```typescript
protected textEncoder: InstanceType<typeof TextEncoder> = new TextEncoder();
```

使用 Web API `TextEncoder` 进行 UTF-8 编码。`TextEncoder` 默认使用 UTF-8 编码，在浏览器和 Node.js 18+ 中均可用。

### 核心方法

#### `parse(text: string): Promise<Uint8Array>`

```typescript
parse(text: string): Promise<Uint8Array> {
  return Promise.resolve(this.textEncoder.encode(text));
}
```

将 UTF-8 字符串编码为字节数组。例如：
- `"hello"` → `Uint8Array [104, 101, 108, 108, 111]`
- `"你好"` → `Uint8Array [228, 189, 160, 229, 165, 189]`（UTF-8 多字节编码）

#### `getFormatInstructions(): string`

```typescript
getFormatInstructions(): string {
  return "";
}
```

无特殊格式要求，返回空字符串。

## 使用场景

### 1. HTTP 流式响应

```typescript
import { BytesOutputParser } from "@langchain/core/output_parsers";

// 在 HTTP 处理程序中，可以直接将字节流写入响应
const chain = model.pipe(new BytesOutputParser());
const stream = await chain.stream("Tell me a story");

// 写入 HTTP 响应
for await (const chunk of stream) {
  res.write(chunk);  // chunk 是 Uint8Array
}
```

### 2. 与 ReadableStream 结合

```typescript
const stream = await chain.stream(input);
const readableStream = IterableReadableStream.fromAsyncGenerator(stream);
// readableStream 可以直接传给 Response（如 Next.js API route）
return new Response(readableStream);
```

### 3. 二进制存储

当需要将 LLM 输出存储为二进制数据（如 blob 存储）时，`BytesOutputParser` 提供了直接的转换。

## 流式处理行为

由于继承了 `BaseTransformOutputParser`，`BytesOutputParser` 的 `_transform` 方法会对每个流入的文本 chunk 单独调用 `parse`，将每个文本片段独立编码为字节数组并立即输出：

```
text chunk₁ → encode → Uint8Array₁ (yield)
text chunk₂ → encode → Uint8Array₂ (yield)
...
```

这意味着在流式场景中，每个 `Uint8Array` 对应一个文本片段的编码，接收方需要将这些字节数组按顺序拼接才能得到完整内容。

## 设计思路

`BytesOutputParser` 体现了 LangChain 解析器的"单一职责"原则：将 LLM 文本转为字节这一特定需求封装为可组合的 Runnable 单元，使其可以无缝集成到任何 RunnableSequence 中。

## 与其他文件的关系

- **继承自**：`transform.ts` 中的 `BaseTransformOutputParser`
- 这是一个叶子类，无其他类继承自它
