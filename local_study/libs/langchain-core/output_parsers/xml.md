# output_parsers/xml.ts 代码解释

## 概述

`xml.ts` 定义了 `XMLOutputParser`，用于将 LLM 的文本输出解析为 XML 格式并转换为 JavaScript 对象树。它使用 SAX（Simple API for XML）解析器进行流式 XML 解析，支持增量解析和 diff 模式。

## 核心类型定义

### `Content` 类型

```typescript
export type Content = string | undefined | Array<{ [key: string]: Content }>;
```

XML 节点内容的递归类型：
- `string` — 叶节点的文本内容
- `undefined` — 空节点
- `Array<{ [key: string]: Content }>` — 包含子节点的数组

### `XMLResult` 类型

```typescript
export type XMLResult = {
  [key: string]: Content;
};
```

解析结果对象，键为 XML 标签名，值为对应内容。

### `XMLOutputParserFields` 接口

```typescript
export interface XMLOutputParserFields extends BaseCumulativeTransformOutputParserInput {
  tags?: string[];
}
```

构造函数参数，`tags` 为可选的标签列表，用于在 `getFormatInstructions` 中生成提示词格式约束。

## XML 格式指令模板

```typescript
export const XML_FORMAT_INSTRUCTIONS = `The output should be formatted as a XML file.
1. Output should conform to the tags below.
...
Here are the output tags:
\`\`\`
{tags}
\`\`\``;
```

包含示例展示合法和非法 XML 格式，帮助 LLM 理解期望的输出结构。

## 核心类分析

### `XMLOutputParser`

```typescript
export class XMLOutputParser extends BaseCumulativeTransformOutputParser<XMLResult>
```

**继承关系**：继承自 `BaseCumulativeTransformOutputParser<XMLResult>`，具备流式累积和 diff 支持。

**序列化标识**：
- `static lc_name() { return "XMLOutputParser"; }`
- `lc_namespace = ["langchain_core", "output_parsers"]`
- `lc_serializable = true`

### 关键方法

#### `getFormatInstructions(): string`

```typescript
getFormatInstructions(): string {
  const withTags = !!(this.tags && this.tags.length > 0);
  return withTags
    ? XML_FORMAT_INSTRUCTIONS.replace("{tags}", this.tags?.join(", ") ?? "")
    : XML_FORMAT_INSTRUCTIONS;
}
```

若构造时提供了 `tags`，则将模板中的 `{tags}` 替换为具体标签列表（逗号分隔）。

#### `parse(text: string): Promise<XMLResult>`

调用 `parseXMLMarkdown(text)`，支持 markdown 代码块包裹的 XML。

#### `parsePartialResult(generations): Promise<XMLResult | undefined>`

流式场景下，对累积文本进行部分 XML 解析尝试。

## SAX 解析实现

### `ParsedResult` 内部类型

```typescript
type ParsedResult = {
  name: string;
  attributes: Record<string, any>;
  children: Array<ParsedResult>;
  text?: string;
  isSelfClosing: boolean;
};
```

SAX 解析过程中构建的中间树结构。

### `parseXMLMarkdown(s: string): XMLResult` 函数

这是核心解析函数，步骤如下：

**1. 文本清理**

```typescript
const strip = (text: string) =>
  text.split("\n")
      .map((line) => line.replace(/^\s+/, ""))
      .join("\n")
      .trim();
```

移除每行前导空白，确保 SAX 解析器能正确处理缩进格式的 XML。

**2. 提取 XML 内容**

```typescript
const match = /```(xml)?(.*)```/s.exec(cleanedString);
const xmlString = match ? match[2] : cleanedString;
```

若 LLM 输出了 markdown 代码块（包含 xml 标识或不含），自动提取其中的 XML 文本。

**3. SAX 事件驱动解析**

使用 `sax.parser(true)`（严格模式）创建解析器，通过以下事件处理器构建树：

| 事件 | 处理逻辑 |
|------|---------|
| `onopentag` | 创建新节点，若不是根节点则加入父节点的 `children`；推入 `elementStack` |
| `onclosetag` | 从 `elementStack` 弹出节点，若栈空说明是根节点 |
| `ontext` | 将文本累加到当前节点的 `text` 属性 |
| `onattribute` | 将属性加入当前节点的 `attributes` 字典 |

元素栈 `elementStack` 维护当前解析路径，实现嵌套结构的正确构建。

**4. 移除 XML 声明**

```typescript
if (parsedResult && parsedResult.name === "?xml") {
  parsedResult = parsedResult.children[0] as ParsedResult;
}
```

自动跳过 `<?xml version="1.0"?>` 声明，直接取根元素。

### `parseParsedResult(input: ParsedResult): XMLResult` 函数

将中间树结构转换为最终的 `XMLResult` 格式：

```typescript
const parseParsedResult = (input: ParsedResult): XMLResult => {
  if (Object.keys(input).length === 0) return {};
  const result: XMLResult = {};
  if (input.children.length > 0) {
    result[input.name] = input.children.map(parseParsedResult);
    return result;
  } else {
    result[input.name] = input.text ?? undefined;
    return result;
  }
};
```

- 有子节点：值为子节点解析结果的数组
- 无子节点：值为文本内容

## 解析示例

输入 XML：
```xml
<root>
  <person>
    <name>Alice</name>
    <age>30</age>
  </person>
</root>
```

解析结果：
```javascript
{
  root: [
    {
      person: [
        { name: "Alice" },
        { age: "30" }
      ]
    }
  ]
}
```

## 设计思路

### 为何选择 SAX 而非 DOM

SAX（流式 API）相比 DOM 解析有以下优势：
1. **内存效率**：不需要在内存中建立完整 DOM 树
2. **流式友好**：可以处理部分完整的 XML（虽然部分解析可能有限制）
3. **轻量**：适合在各种 JS 环境（包括边缘计算）中运行

### `_diff` 机制

与 `JsonOutputParser` 类似，当累积解析结果变化时，可以输出 JSON Patch 格式的差异，用于流式更新前端 UI。

## 与其他文件的关系

- **继承自**：`transform.ts` 中的 `BaseCumulativeTransformOutputParser`
- **依赖**：
  - `../utils/sax-js/sax.js` - SAX 解析器（内置）
  - `../utils/json_patch.js` - diff 功能
  - `../outputs.js` - `ChatGeneration`、`Generation` 类型
