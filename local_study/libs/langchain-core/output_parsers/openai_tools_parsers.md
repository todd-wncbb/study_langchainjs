# output_parsers/openai_tools/json_output_tools_parsers.ts 代码解释

## 概述

此文件定义了处理 OpenAI **Tool Calling**（工具调用，也称为 function calling 新版）输出的解析器。Tool Calling 是 OpenAI 推出的新一代函数调用 API，允许模型同时调用多个工具，并通过标准化的 `tool_calls` 字段传递调用信息。

## 核心类型定义

### `ParsedToolCall`

```typescript
export type ParsedToolCall = {
  id?: string;     // 工具调用 ID
  type: string;    // 工具名称（对应 keyName）
  args: Record<string, any>;  // 工具参数
};
```

解析后的工具调用结构，`type` 字段存储工具名称（为向后兼容而命名为 `type`）。

## 工具函数

### `parseToolCall(rawToolCall, options?): ToolCall | undefined`

```typescript
export function parseToolCall(rawToolCall, options?: { returnId?, partial? }): ToolCall | undefined
```

将原始工具调用对象（来自 `additional_kwargs.tool_calls`）解析为标准 `ToolCall` 格式。

**`partial` 模式**：
```typescript
if (options?.partial) {
  functionArgs = parsePartialJson(rawToolCall.function.arguments ?? "{}");
  // 返回 undefined 而不是抛出异常（如果解析失败）
} else {
  functionArgs = JSON.parse(rawToolCall.function.arguments);
  // 严格解析，失败时抛出 OutputParserException
}
```

- `partial=true`：用于流式场景，允许参数 JSON 不完整
- `partial=false`（默认）：严格解析，完整 JSON 才能通过

### `convertLangChainToolCallToOpenAI(toolCall: ToolCall)`

反向转换：将 LangChain 的 `ToolCall` 格式转回 OpenAI 格式。要求 `id` 字段必须存在。

```typescript
return {
  id: toolCall.id,
  type: "function",
  function: {
    name: toolCall.name,
    arguments: JSON.stringify(toolCall.args),
  },
};
```

### `makeInvalidToolCall(rawToolCall, errorMsg?): InvalidToolCall`

当工具调用解析失败时，创建一个 `InvalidToolCall` 对象记录原始数据和错误信息，而不是直接丢弃失败的调用。

## 核心类分析

### `JsonOutputToolsParser<T>`

```typescript
export class JsonOutputToolsParser<T> extends BaseCumulativeTransformOutputParser<T>
```

解析包含工具调用的 ChatGeneration 输出，返回所有工具调用的数组。

**`returnId` 属性**：控制解析结果中是否包含工具调用 ID（默认 `false`）。

#### `parsePartialResult(generations, partial=true): Promise<any>`

核心解析逻辑，处理两种工具调用格式：

**格式一：现代 `tool_calls` 格式（优先）**
```typescript
if (isAIMessage(message) && message.tool_calls?.length) {
  toolCalls = message.tool_calls.map((toolCall) => {
    const { id, ...rest } = toolCall;
    return this.returnId ? { id, ...rest } : rest;
  });
}
```

**格式二：旧版 `additional_kwargs.tool_calls` 格式（兼容）**
```typescript
else if (message.additional_kwargs.tool_calls !== undefined) {
  const rawToolCalls = JSON.parse(JSON.stringify(message.additional_kwargs.tool_calls));
  toolCalls = rawToolCalls.map((rawToolCall) =>
    parseToolCall(rawToolCall, { returnId: this.returnId, partial })
  );
}
```

最终将工具调用转换为向后兼容的 `ParsedToolCall` 格式：
```typescript
const backwardsCompatibleToolCall: ParsedToolCall = {
  type: toolCall.name,  // 工具名放在 type 字段
  args: toolCall.args,
  id: toolCall.id,
};
```

---

### `JsonOutputKeyToolsParser<T>`

```typescript
export class JsonOutputKeyToolsParser<T extends Record<string, any>>
  extends JsonOutputToolsParser<T>
```

在 `JsonOutputToolsParser` 基础上，添加了按工具名过滤和可选的 Zod/Standard Schema 验证功能。

**适用场景**：当期望 LLM 只调用某一个特定工具时（如结构化提取任务）。

#### 关键属性

| 属性 | 说明 |
|------|------|
| `keyName: string` | 要过滤的工具名称 |
| `returnSingle: boolean` | 是否只返回第一个匹配结果（默认 `false`） |
| `zodSchema?: InteropZodType<T>` | 可选的 Zod 验证 schema |
| `serializableSchema?` | 可选的 Standard Schema 验证 |

#### 构造函数重载

支持多种重载形式（Zod v3、Zod v4、Interop、Serializable Schema），通过 `"zodSchema" in params` 判断传入的是哪种 schema 类型。

#### `_validateResult(result: unknown): Promise<T>`

```typescript
protected async _validateResult(result: unknown): Promise<T> {
  if (this.serializableSchema !== undefined) {
    const validated = await this.serializableSchema["~standard"].validate(result);
    if (validated.issues) throw new OutputParserException(...);
    return validated.value as T;
  }
  if (this.zodSchema === undefined) return result as T;
  const zodParsedResult = await interopSafeParseAsync(this.zodSchema, result);
  if (zodParsedResult.success) return zodParsedResult.data;
  else throw new OutputParserException(...);
}
```

若提供了 schema，在解析结果上运行验证；否则直接返回。

#### `parsePartialResult(generations): Promise<any>`

```typescript
// 1. 调用父类获取所有工具调用
const results = await super.parsePartialResult(generations);
// 2. 按 keyName 过滤
const matchingResults = results.filter(
  (result: ParsedToolCall) => result.type === this.keyName
);
// 3. 处理 returnId 和 returnSingle 选项
if (!this.returnId) {
  returnedValues = matchingResults.map((result) => result.args);
}
if (this.returnSingle) return returnedValues[0];
return returnedValues;
```

#### `parseResult(generations): Promise<any>`

完整解析（非流式），在返回前对每个结果调用 `_validateResult` 进行 schema 验证。

## 使用示例

```typescript
import { JsonOutputKeyToolsParser } from "@langchain/core/output_parsers/openai_tools";
import { z } from "zod";
import { ChatOpenAI } from "@langchain/openai";

const schema = z.object({
  name: z.string(),
  age: z.number(),
});

const model = new ChatOpenAI({ model: "gpt-4o" });
const modelWithTools = model.bindTools([{
  name: "extract_person",
  description: "Extract person information",
  schema,
}]);

const parser = new JsonOutputKeyToolsParser({
  keyName: "extract_person",
  returnSingle: true,
  zodSchema: schema,
});

const chain = modelWithTools.pipe(parser);
const result = await chain.invoke("John is 30 years old");
// { name: "John", age: 30 }
```

## 设计思路

### 双格式兼容

OpenAI 有两代工具调用 API：旧版通过 `additional_kwargs.tool_calls` 传递，新版通过消息的 `tool_calls` 字段传递。`JsonOutputToolsParser` 同时处理两种格式，保证了向后兼容性。

### 流式场景的部分解析

工具参数（JSON 字符串）在流式传输时可能不完整，`partial=true` 模式通过 `parsePartialJson` 处理不完整 JSON，使流式 UI 更新成为可能。

## 与其他文件的关系

- **继承自**：`transform.ts` 中的 `BaseCumulativeTransformOutputParser`
- **依赖**：
  - `json.ts` — `parsePartialJson`
  - `../messages/tool.js` — `InvalidToolCall`, `ToolCall` 类型
  - `../messages/ai.js` — `isAIMessage`
  - `../utils/standard_schema.js` — `SerializableSchema`
