# output_parsers/list.ts 代码解释

## 概述

`list.ts` 定义了一系列将 LLM 文本输出解析为列表（字符串数组）的解析器，包括抽象基类 `ListOutputParser` 以及四个具体实现：逗号分隔、自定义分隔符、编号列表和 Markdown 项目符号列表解析器。

## 核心类分析

### `ListOutputParser`（抽象基类）

```typescript
export abstract class ListOutputParser extends BaseTransformOutputParser<string[]>
```

**继承关系**：继承自 `BaseTransformOutputParser<string[]>`，支持流式处理。

**属性**：
- `re?: RegExp` — 可选的正则表达式，用于从文本中提取列表项（由子类设置）

### `_transform` 方法

这是 `ListOutputParser` 流式处理的核心逻辑，是一个异步生成器：

```typescript
async *_transform(
  inputGenerator: AsyncGenerator<string | BaseMessage>
): AsyncGenerator<string[]>
```

**处理流程**：

流入的每个 chunk 都追加到 `buffer`（缓冲区），然后根据是否设置了 `this.re` 分为两种处理路径：

**路径一：无正则（调用 `parse` 方法）**
```
buffer += chunk
parts = await this.parse(buffer)  // 解析当前缓冲区
if (parts.length > 1) {
    // 输出除最后一个之外的所有部分
    for (part of parts.slice(0, -1)) yield [part]
    buffer = parts[parts.length - 1]  // 保留最后一个
}
```

逻辑说明：若解析出多个部分，可以确定除最后一个之外的所有部分已经完整（分隔符已出现），所以逐个 yield 它们，同时保留最后一个在缓冲区等待更多数据。

**路径二：有正则（扫描匹配）**
```
matches = [...buffer.matchAll(this.re)]
if (matches.length > 1) {
    // 输出除最后一个之外的所有匹配
    for (match of matches.slice(0, -1)) {
        yield [match[1]]
        doneIdx += match.index + match[0].length
    }
    buffer = buffer.slice(doneIdx)  // 保留未处理部分
}
```

正则方式通过追踪已处理的字节偏移量 `doneIdx` 来裁切缓冲区。

**结束处理**：
```typescript
// yield 最后剩余的部分
for (const part of await this.parse(buffer)) {
  yield [part];
}
```

所有 chunk 处理完后，对剩余缓冲区调用 `parse` 并 yield 每个结果。

---

### `CommaSeparatedListOutputParser`

```typescript
export class CommaSeparatedListOutputParser extends ListOutputParser
```

**序列化**：`lc_name() = "CommaSeparatedListOutputParser"`, `lc_serializable = true`

**`parse(text: string): Promise<string[]>`**

```typescript
async parse(text: string): Promise<string[]> {
  try {
    return text.trim().split(",").map((s) => s.trim());
  } catch {
    throw new OutputParserException(`Could not parse output: ${text}`, text);
  }
}
```

按逗号分割后对每个项目去除首尾空白。

**`getFormatInstructions(): string`**

```
"Your response should be a list of comma separated values, eg: `foo, bar, baz`"
```

---

### `CustomListOutputParser`

```typescript
export class CustomListOutputParser extends ListOutputParser
```

允许自定义分隔符和预期列表长度。

**构造参数**：
- `length?: number` — 期望的列表项数量（不指定则不检查）
- `separator?: string` — 分隔符，默认为 `","`

**`parse(text: string): Promise<string[]>`**

```typescript
const items = text.trim().split(this.separator).map((s) => s.trim());
if (this.length !== undefined && items.length !== this.length) {
  throw new OutputParserException(`Incorrect number of items. Expected ${this.length}, got ${items.length}.`);
}
```

若指定了 `length`，解析后会验证项目数量是否匹配，不匹配则抛出 `OutputParserException`。

**`getFormatInstructions(): string`**

生成带有长度和分隔符信息的格式说明：
```
"Your response should be a list of 3 items separated by ";" (eg: `foo; bar; baz`)"
```

---

### `NumberedListOutputParser`

```typescript
export class NumberedListOutputParser extends ListOutputParser
```

**正则表达式**：
```typescript
re = /\d+\.\s([^\n]+)/g;
```

匹配格式为 `1. item text` 的编号列表项，提取捕获组1（项目文本）。

**`parse(text: string): Promise<string[]>`**

```typescript
async parse(text: string): Promise<string[]> {
  return [...(text.matchAll(this.re) ?? [])].map((m) => m[1]);
}
```

对 LLM 格式说明：
```
"Your response should be a numbered list with each item on a new line. For example: \n\n1. foo\n\n2. bar\n\n3. baz"
```

---

### `MarkdownListOutputParser`

```typescript
export class MarkdownListOutputParser extends ListOutputParser
```

**注意**：`lc_name()` 也返回 `"NumberedListOutputParser"`，这是一个命名冲突（可能是历史遗留 bug）。

**正则表达式**：
```typescript
re = /^\s*[-*]\s([^\n]+)$/gm;
```

匹配 Markdown 无序列表项（`- item` 或 `* item`），使用 `m` 多行标志使 `^` 和 `$` 在每行开头/结尾匹配。

**`parse(text: string): Promise<string[]>`**

```typescript
async parse(text: string): Promise<string[]> {
  return [...(text.matchAll(this.re) ?? [])].map((m) => m[1]);
}
```

## 流式 yield 机制说明

`ListOutputParser` 的 `_transform` 采用了一个精妙的渐进式 yield 策略：

```
输入流: "apple, banana, cherry"
---逐步到达---
chunk1: "apple, bana"  → buffer="apple, bana" → parse → ["apple", "bana"] → yield ["apple"], buffer="bana"
chunk2: "na, cherry"   → buffer="bana na, cherry" → parse → ["bana na", "cherry"] → yield ["bana na"], buffer="cherry"
结束               → parse("cherry") → yield ["cherry"]
```

这保证了可以尽早输出已完整的列表项，而不需要等待整个响应完成。

## 与其他文件的关系

- **继承自**：`transform.ts` 中的 `BaseTransformOutputParser`
- **依赖**：
  - `base.ts` 中的 `OutputParserException`
  - `../messages/index.js` 中的 `BaseMessage`
