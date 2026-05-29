# language_models/structured_output.ts — 结构化输出工具函数

## 文件概述

`structured_output.ts` 提供了三个辅助函数，用于在 `withStructuredOutput()` 的实现中构建 output parser pipeline。它抽象了"根据 schema 类型选择解析器"和"组装带/不带原始输出的管道"两个通用操作。

---

## `createContentParser(schema)`

**用途**：用于 `jsonMode` / `jsonSchema` 方式，LLM 返回 JSON 文本时的解析器选择。

```typescript
function createContentParser<RunOutput>(
  schema: InteropZodType<RunOutput> | SerializableSchema<RunOutput> | Record<string, any>
): BaseOutputParser<RunOutput>
```

选择逻辑：
- Zod schema (`isInteropZodSchema`) → `StructuredOutputParser.fromZodSchema(schema)`（带 Zod 验证）
- Standard Schema (`isSerializableSchema`) → `StandardSchemaOutputParser.fromSerializableSchema(schema)`（带标准 schema 验证）
- 普通 JSON Schema（对象）→ `new JsonOutputParser<RunOutput>()`（无验证）

---

## `createFunctionCallingParser(schema, keyName, ParserClass?)`

**用途**：用于 `functionCalling` 方式，LLM 返回 tool calls 时的解析器选择。

```typescript
function createFunctionCallingParser<RunOutput>(
  schema: ...,
  keyName: string,          // 函数/工具名称
  ParserClass?: Constructor  // 默认 JsonOutputKeyToolsParser
): BaseLLMOutputParser<RunOutput>
```

同样按 schema 类型选择，但会传入 `zodSchema` / `serializableSchema` 参数给解析器以启用验证。

---

## `assembleStructuredOutputPipeline(llm, outputParser, includeRaw?, runName?)`

**用途**：将 LLM 和 output parser 组合成最终的 Runnable pipeline。

```typescript
function assembleStructuredOutputPipeline<RunOutput>(
  llm: Runnable<BaseLanguageModelInput>,
  outputParser: Runnable<any, RunOutput>,
  includeRaw?: boolean,
  runName?: string
): Runnable<..., RunOutput> | Runnable<..., { raw: BaseMessage; parsed: RunOutput }>
```

**`includeRaw = false`（默认）**：
```
llm → outputParser
```
返回 `RunOutput`。

**`includeRaw = true`**：
```
input → { raw: llm(input) }
      → RunnablePassthrough.assign({ parsed: outputParser(raw) })
         .withFallbacks([RunnablePassthrough.assign({ parsed: () => null })])
```
如果 outputParser 抛错，`parsed` 回退为 `null`，而不是整个链崩溃。返回 `{ raw: BaseMessage, parsed: RunOutput }`。

---

## 设计思路

- 把"选解析器"和"组装 pipeline"拆成独立函数，provider 实现 `withStructuredOutput` 时可以只复用部分逻辑（例如 OpenAI 只重用 `assembleStructuredOutputPipeline`，但用自己的解析器）。
- `includeRaw` 的 fallback 设计使调试更友好：即使结构化解析失败，也能看到 LLM 原始输出。

---

## 与其他文件的关系

| 文件 | 关系 |
|------|------|
| `language_models/chat_models.ts` | `withStructuredOutput` 调用 `assembleStructuredOutputPipeline` |
| `output_parsers/structured.ts` | `StructuredOutputParser` |
| `output_parsers/json.ts` | `JsonOutputParser` |
| `output_parsers/standard_schema.ts` | `StandardSchemaOutputParser` |
| `output_parsers/openai_tools/` | `JsonOutputKeyToolsParser` |
| `runnables/base.ts` | `RunnablePassthrough`, `RunnableSequence` |
