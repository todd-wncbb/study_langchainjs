# output_parsers/json.ts 代码解释

## 概述

`json.ts` 定义了 `JsonOutputParser`，用于将 LLM 的文本输出解析为 JSON 对象。它支持流式输入下的增量解析（partial JSON），并可选地以 diff（差异）格式输出变化。

## 核心类分析

### `JsonOutputParser<T>`

```typescript
export class JsonOutputParser<
  T extends Record<string, any> = Record<string, any>,
> extends BaseCumulativeTransformOutputParser<T>
```

**继承关系**：继承自 `BaseCumulativeTransformOutputParser<T>`（来自 `transform.ts`），具备：
- 流式累积处理能力（每个 chunk 叠加到已有内容上）
- diff 模式支持（只输出相对前一次的变化）

**序列化标识**：
- `static lc_name() { return "JsonOutputParser"; }`
- `lc_namespace = ["langchain_core", "output_parsers"]`
- `lc_serializable = true`

### 关键方法详解

#### `_concatOutputChunks<T>(first: T, second: T): T`

```typescript
override _concatOutputChunks<T>(first: T, second: T): T {
  if (this.diff) {
    return super._concatOutputChunks(first, second);
  }
  return second;
}
```

**重要**：当不使用 diff 模式时，`_concatOutputChunks` 直接返回 `second`（即最新状态），而不是将两个值合并。这是因为 JSON 解析器每次都重新解析完整的累积文本，不需要对 JavaScript 对象进行叠加合并。

当 `diff=true` 时，才调用父类的合并逻辑。

#### `_diff(prev, next): Operation[] | undefined`

```typescript
protected _diff(prev, next): Operation[] | undefined {
  if (!next) return undefined;
  if (!prev) return [{ op: "replace", path: "", value: next }];
  return compare(prev, next);
}
```

使用 JSON Patch 格式（RFC 6902）描述对象之间的差异：
- 若 `next` 为空，返回 `undefined`（无变化）
- 若 `prev` 为空（第一次有值），返回 `replace` 操作代表初始化整个对象
- 否则使用 `compare` 函数生成差异操作列表

#### `parsePartialResult(generations): Promise<T | undefined>`

```typescript
async parsePartialResult(generations): Promise<T | undefined> {
  return parseJsonMarkdown(generations[0].text) as T | undefined;
}
```

用于流式场景，尝试从**部分完整**的 JSON 文本中解析出结构。使用 `parseJsonMarkdown` 工具函数，该函数：
1. 先尝试提取 markdown 代码块（```json ... ```）中的内容
2. 尝试解析可能不完整的 JSON（部分解析）

#### `parse(text: string): Promise<T>`

```typescript
async parse(text: string): Promise<T> {
  return parseJsonMarkdown(text, JSON.parse) as T;
}
```

完整解析：传入 `JSON.parse` 作为解析函数，要求 JSON 必须完整合法。

#### `_baseMessageToString(message: BaseMessage): string`

```typescript
protected _baseMessageToString(message: BaseMessage): string {
  return message.text;
}
```

使用 `message.text` 属性（而不是直接访问 `content`），这是为了统一处理字符串内容和 `ContentBlock[]` 数组两种形式。`text` 属性会自动从文本块中提取内容。

### 导出的工具函数

```typescript
export { parsePartialJson, parseJsonMarkdown };
```

`json.ts` 将 `parsePartialJson` 和 `parseJsonMarkdown` 重新导出，方便其他模块使用这些低层工具函数。

## 流式处理机制

`JsonOutputParser` 的流式处理流程（由父类 `BaseCumulativeTransformOutputParser._transform` 驱动）：

```
chunk₁ → accGen₁ → parsePartialResult → parsedObj₁ (可能 undefined)
chunk₂ → accGen₂ → parsePartialResult → parsedObj₂ (可能部分解析)
chunk₃ → accGen₃ → parsePartialResult → parsedObj₃ (完整 JSON)
...
```

每次新 chunk 到来时：
1. 累积到 `accGen`（文本拼接）
2. 调用 `parsePartialResult` 尝试解析当前累积文本
3. 若解析结果与上次不同（通过 `deepCompareStrict` 比较），则 yield 新结果（或 diff）

## diff 模式

当构造时传入 `{ diff: true }` 时，输出变为 JSON Patch 操作数组：

```typescript
const parser = new JsonOutputParser({ diff: true });
// 流中输出类似：
// [{"op":"replace","path":"","value":{"name":"John"}}]
// [{"op":"add","path":"/age","value":30}]
```

非 diff 模式（默认）下，每次输出完整的当前 JSON 对象状态。

## 使用示例

```typescript
import { JsonOutputParser } from "@langchain/core/output_parsers";

const parser = new JsonOutputParser<{ name: string; age: number }>();

// 非流式
const result = await parser.parse('```json\n{"name": "Alice", "age": 30}\n```');
// { name: "Alice", age: 30 }

// 链式调用
const chain = model.pipe(new JsonOutputParser());
const obj = await chain.invoke("给我一个包含 name 和 age 的 JSON 对象");
```

## 与其他文件的关系

- **继承自**：`transform.ts` 中的 `BaseCumulativeTransformOutputParser`
- **依赖**：
  - `../utils/json_patch.js` - `Operation` 类型和 `compare` 函数（JSON diff）
  - `../utils/json.js` - `parseJsonMarkdown`、`parsePartialJson`（JSON 解析工具）
  - `../outputs.js` - `ChatGeneration`、`Generation` 类型
- **被使用**：`openai_tools/json_output_tools_parsers.ts` 和 `openai_functions/json_output_functions_parsers.ts` 中使用了 `parsePartialJson`
