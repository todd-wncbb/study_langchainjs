# output_parsers/standard_schema.ts 代码解释

## 概述

`standard_schema.ts` 定义了 `StandardSchemaOutputParser`，它基于 [Standard Schema](https://github.com/standard-schema/standard-schema) 规范（`@standard-schema/spec`）实现结构化输出解析。Standard Schema 是一个跨框架的 TypeScript schema 验证标准，使得 Zod、Valibot、ArkType 等不同验证库可以通过统一接口与 LangChain 集成。

## 背景：Standard Schema 规范

Standard Schema 规范定义了一个通用接口 `StandardSchemaV1<Output, Input>`：

```typescript
interface StandardSchemaV1<Output, Input = Output> {
  readonly "~standard": {
    readonly version: 1;
    readonly vendor: string;
    readonly validate: (value: unknown) => Result<Output> | Promise<Result<Output>>;
    readonly types?: Types<Output, Input>;
  };
}
```

任何实现了 `["~standard"].validate` 方法的 schema 对象都符合此规范。Zod v3.24+、Valibot、ArkType 等库均已支持此规范。

## 核心类分析

### `StandardSchemaOutputParser<RunOutput>`

```typescript
export class StandardSchemaOutputParser<
  RunOutput extends Record<string, any> = Record<string, any>,
> extends BaseOutputParser<RunOutput>
```

**继承关系**：继承自 `BaseOutputParser<RunOutput>`（来自 `base.ts`）。

**序列化标识**：
- `static lc_name() { return "StandardSchemaOutputParser"; }`
- `lc_namespace = ["langchain", "output_parsers", "standard_schema"]`

### 私有属性

```typescript
private readonly schema: StandardSchemaV1<RunOutput>;
```

存储传入的 Standard Schema 实例。

### 工厂方法

```typescript
static fromSerializableSchema<RunOutput extends Record<string, any>>(
  schema: StandardSchemaV1<RunOutput>
) {
  return new this(schema);
}
```

静态工厂方法，命名上暗示此 schema 应是"可序列化的"（虽然实际未强制要求）。

### 核心方法

#### `parse(text: string): Promise<RunOutput>`

```typescript
async parse(text: string): Promise<RunOutput> {
  try {
    const json = parseJsonMarkdown(text, JSON.parse);
    const result = await this.schema["~standard"].validate(json);
    if (result.issues) {
      throw new Error(`Validation failed: ${JSON.stringify(result.issues)}`);
    }
    return result.value as RunOutput;
  } catch (e) {
    throw new OutputParserException(
      `Failed to parse. Text: "${text}". Error: ${e}`,
      text
    );
  }
}
```

**两步处理**：
1. **JSON 解析**：使用 `parseJsonMarkdown(text, JSON.parse)` 提取并解析 JSON 内容（支持 markdown 代码块）
2. **Schema 验证**：通过 `schema["~standard"].validate(json)` 调用验证函数

**验证结果**：
- `result.issues` 存在 → 验证失败，抛出含详细错误信息的 `OutputParserException`
- `result.value` 存在 → 验证成功，返回类型安全的值

#### `_baseMessageToString(message: BaseMessage): string`

```typescript
protected override _baseMessageToString(message: BaseMessage): string {
  return message.text;
}
```

使用 `message.text` 属性以统一处理字符串和 ContentBlock[] 内容。

#### `getFormatInstructions(): string`

返回空字符串。与 `StructuredOutputParser` 不同，`StandardSchemaOutputParser` 不自动生成格式说明（因为 Standard Schema 规范不强制要求 schema 能够生成 JSON Schema 表示）。

## 与 `StructuredOutputParser` 的对比

| 特性 | `StructuredOutputParser` | `StandardSchemaOutputParser` |
|------|------------------------|------------------------------|
| Schema 类型 | Zod 专用（v3/v4 interop） | 任何 Standard Schema 兼容库 |
| 格式说明生成 | 支持（生成 JSON Schema） | 不支持 |
| 验证接口 | `zod.parse`/`safeParse` | `schema["~standard"].validate` |
| 适用场景 | Zod 用户 | 跨验证库场景 |

## 使用示例

```typescript
import { StandardSchemaOutputParser } from "@langchain/core/output_parsers";
import { z } from "zod"; // Zod 4.x 原生支持 Standard Schema

const schema = z.object({
  name: z.string(),
  score: z.number().min(0).max(100),
});

// Zod v4 schema 本身就是 StandardSchemaV1 兼容的
const parser = new StandardSchemaOutputParser(schema);

const result = await parser.parse('{"name": "Alice", "score": 95}');
// { name: "Alice", score: 95 }
```

使用 Valibot（另一个 Standard Schema 兼容库）：

```typescript
import * as v from "valibot";

const schema = v.object({
  name: v.string(),
  score: v.pipe(v.number(), v.minValue(0), v.maxValue(100)),
});

const parser = new StandardSchemaOutputParser(schema);
```

## 设计思路

`StandardSchemaOutputParser` 体现了 LangChain 对生态兼容性的重视。通过采用 Standard Schema 规范：
1. 用户不必依赖特定的验证库
2. 可以在不同项目中使用自己偏好的验证框架
3. 未来出现新的验证库时，只要实现了 Standard Schema 接口就可以直接使用

## 与其他文件的关系

- **继承自**：`base.ts` 中的 `BaseOutputParser`
- **依赖**：
  - `@standard-schema/spec` — `StandardSchemaV1` 接口定义
  - `json.ts` — `parseJsonMarkdown` 工具函数
  - `../messages/index.js` — `BaseMessage` 类型
