# output_parsers/structured.ts 代码解释

## 概述

`structured.ts` 定义了基于 Zod schema 的结构化输出解析器，能够将 LLM 输出的文本（通常是 JSON 格式）解析为经过类型验证的 TypeScript 对象。它提供三个解析器类以适应不同的使用场景。

## 核心类分析

### `StructuredOutputParser<T>`

```typescript
export class StructuredOutputParser<T extends InteropZodType>
  extends BaseOutputParser<InferInteropZodOutput<T>>
```

**泛型约束**：`T extends InteropZodType` 表示 schema 必须是 Zod 兼容类型（支持 Zod v3 和 v4）。`InferInteropZodOutput<T>` 自动推断解析后的 TypeScript 类型。

**序列化**：`lc_serializable = false`（不支持序列化，因为 Zod schema 无法序列化，`toJSON()` 返回 `toJSONNotImplemented()`）。

#### 静态工厂方法

**`fromZodSchema<T>(schema: T)`**
```typescript
static fromZodSchema<T extends InteropZodType>(schema: T) {
  return new this(schema);
}
```

直接从 Zod schema 创建解析器。

**`fromNamesAndDescriptions<S>(schemas: S)`**
```typescript
static fromNamesAndDescriptions<S extends { [key: string]: string }>(schemas: S) {
  const zodSchema = z.object(
    Object.fromEntries(
      Object.entries(schemas).map(
        ([name, description]) => [name, z.string().describe(description)] as const
      )
    )
  );
  return new this(zodSchema);
}
```

从名称-描述映射创建 schema（每个字段都是带描述的字符串），适合快速定义简单的结构化输出。

#### `getFormatInstructions(): string`

生成详细的格式提示词，包含：
1. 解释什么是 JSON Schema
2. 示例展示合法和非法格式
3. 当前 schema 的 JSON Schema 表示（通过 `toJsonSchema(this.schema)` 转换）

#### `parse(text: string): Promise<InferInteropZodOutput<T>>`

多步骤解析过程：
```typescript
async parse(text: string): Promise<InferInteropZodOutput<T>> {
  try {
    const trimmedText = text.trim();
    
    // 1. 提取 JSON 字符串（处理 markdown 代码块）
    const json =
      trimmedText.match(/^```(?:json)?\s*([\s\S]*?)```/)?.[1] ||  // 开头的代码块
      trimmedText.match(/```json\s*([\s\S]*?)```/)?.[1] ||          // 任意位置的 json 代码块
      trimmedText;                                                    // 原始文本

    // 2. 转义换行符（防止 JSON 解析失败）
    const escapedJson = json
      .replace(/"([^"\\]*(\\.[^"\\]*)*)"/g, (_match, capturedGroup) => {
        const escapedInsideQuotes = capturedGroup.replace(/\n/g, "\\n");
        return `"${escapedInsideQuotes}"`;
      })
      .replace(/\n/g, "");

    // 3. JSON 解析 + Zod 验证
    return await interopParseAsync(this.schema, JSON.parse(escapedJson));
  } catch (e) {
    throw new OutputParserException(`Failed to parse. Text: "${text}". Error: ${e}`, text);
  }
}
```

**关键处理**：
- 支持三种代码块格式的提取
- 对 JSON 字符串值中的换行符进行转义（LLM 经常会在字符串中输出未转义的换行）
- 使用 `interopParseAsync` 同时支持 Zod v3 和 v4 进行验证

---

### `JsonMarkdownStructuredOutputParser<T>`

```typescript
export class JsonMarkdownStructuredOutputParser<T extends InteropZodType>
  extends StructuredOutputParser<T>
```

继承自 `StructuredOutputParser`，主要重写了 `getFormatInstructions` 以生成更直观的人类可读格式说明（而非 JSON Schema）。

#### `getFormatInstructions(options?: JsonMarkdownFormatInstructionsOptions): string`

```typescript
getFormatInstructions(options?: JsonMarkdownFormatInstructionsOptions): string {
  const interpolationDepth = options?.interpolationDepth ?? 1;
  return `Return a markdown code snippet with a JSON object formatted to look like:\n\`\`\`json\n${
    this._schemaToInstruction(toJsonSchema(this.schema))
      .replaceAll("{", "{".repeat(interpolationDepth))
      .replaceAll("}", "}".repeat(interpolationDepth))
  }\n\`\`\``;
}
```

`interpolationDepth` 参数：当格式说明字符串本身要嵌入到使用 `{variable}` 插值语法的模板中时，需要对 `{` 和 `}` 进行转义（重复相应次数），避免被误识别为模板变量。

#### `_schemaToInstruction(schemaInput, indent): string`

将 JSON Schema 转换为更易读的伪类型表示：

```
// 对象类型：
{
  "name": string // 姓名
  "age": number // 年龄 (optional)
}

// 数组类型：
array[
  string // 标签
]

// 基本类型：
string // 描述
```

处理的 schema 类型：
- `object` with `properties` — 递归生成每个属性
- `array` with `items` — 递归生成元素类型
- 基本类型（string, number 等）— 输出类型名加描述
- `anyOf` — 用换行连接所有候选类型
- nullable 类型 — 追加 `(nullable)` 标记

---

### `AsymmetricStructuredOutputParser<T, Y>`

```typescript
export abstract class AsymmetricStructuredOutputParser<T extends InteropZodType, Y = unknown>
  extends BaseOutputParser<Y>
```

**设计目的**：处理"输入 schema 和输出类型不同"的场景。LLM 按照 `T` schema 输出 JSON，但实际返回值是经过进一步处理的 `Y` 类型。

**工作流程**：
```
LLM 输出文本 → JsonMarkdownStructuredOutputParser<T>.parse → T 的实例
                                                             ↓
                                                   outputProcessor(T) → Y
```

子类只需实现 `outputProcessor`，定义从 `T` 到 `Y` 的转换逻辑。

```typescript
abstract outputProcessor(input: InferInteropZodOutput<T>): Promise<Y>;

async parse(text: string): Promise<Y> {
  const parsedInput = await this.structuredInputParser.parse(text);
  return this.outputProcessor(parsedInput);
}
```

## 使用示例

```typescript
import { z } from "zod";
import { StructuredOutputParser } from "@langchain/core/output_parsers";

const schema = z.object({
  name: z.string().describe("人名"),
  age: z.number().describe("年龄"),
  hobbies: z.array(z.string()).describe("爱好列表"),
});

const parser = StructuredOutputParser.fromZodSchema(schema);

// 在 prompt 中注入格式说明
const formatInstructions = parser.getFormatInstructions();
// "You must format your output as a JSON value that adheres to..."

// 解析输出
const result = await parser.parse('```json\n{"name":"Alice","age":30,"hobbies":["读书","音乐"]}\n```');
// TypeScript 类型: { name: string; age: number; hobbies: string[] }
```

## 设计思路

### InteropZodType 的作用

`InteropZodType` 是一个联合类型，同时支持 Zod v3 和 Zod v4 的 schema 对象。这解决了 LangChain 生态中存在 Zod 版本碎片化的问题——用户可以使用任意版本的 Zod，解析器会自动适配。

### 换行转义的必要性

LLM 常常在 JSON 字符串值中输出字面换行符（而非 `\n` 转义），导致标准 `JSON.parse` 失败。转义处理通过正则仅对字符串值内部的换行进行转义，不影响 JSON 结构本身。

## 与其他文件的关系

- **继承自**：`base.ts` 中的 `BaseOutputParser`
- **依赖**：
  - `zod/v3` — Zod 核心
  - `../utils/types/zod.js` — `InteropZodType`, `interopParseAsync` 等适配工具
  - `../utils/json_schema.js` — `toJsonSchema`（Zod schema 转 JSON Schema）
