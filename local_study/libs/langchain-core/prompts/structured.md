# structured.ts — 结构化输出提示模板

## 文件概述

**文件路径**：`libs/langchain-core/src/prompts/structured.ts`

该文件定义了 `StructuredPrompt`，它是 `ChatPromptTemplate` 的扩展，专门用于与支持**结构化输出**的语言模型配合使用。通过在提示模板中携带 JSON Schema，当使用 `.pipe()` 连接 LLM 时，可以自动配置 `withStructuredOutput()`，确保模型输出符合指定的数据结构。

---

## 核心概念

**结构化输出**是指强制 LLM 以特定 JSON 格式返回响应，常见方式包括：
- `"jsonMode"`：开启 JSON 模式
- `"jsonSchema"`：使用 JSON Schema 约束输出
- `"functionMode"`：通过函数/工具调用实现结构化

`StructuredPrompt` 将这个 Schema 信息与提示模板绑定在一起，使得"提示 + 输出格式"成为一个整体。

---

## 核心接口

### `StructuredPromptInput<RunInput, PartialVariableName>`

```typescript
export interface StructuredPromptInput<
  RunInput extends InputValues = any,
  PartialVariableName extends string = any,
> extends ChatPromptTemplateInput<RunInput, PartialVariableName> {
  schema: Record<string, any>;                              // JSON Schema 定义
  method?: "jsonMode" | "jsonSchema" | "functionMode";     // 结构化输出方法
}
```

**`schema` 字段**：通常是一个符合 JSON Schema 规范的对象，或 Zod schema 转换的对象，描述期望的输出结构。

**`method` 字段**：可选，指定结构化输出的实现方式，若不指定则由 LLM 自行决定最佳方式。

---

## 核心类

### `StructuredPrompt<RunInput, PartialVariableName>`

```typescript
export class StructuredPrompt<
  RunInput extends InputValues = any,
  PartialVariableName extends string = any,
>
  extends ChatPromptTemplate<RunInput, PartialVariableName>
  implements StructuredPromptInput<RunInput, PartialVariableName>
```

**继承关系**：
```
Runnable
  └── BasePromptTemplate
        └── BaseChatPromptTemplate
              └── ChatPromptTemplate
                    └── StructuredPrompt  (本类)
```

**命名空间**：`["langchain_core", "prompts", "structured"]`

**序列化别名**：`schema` → `schema_`（通过 `lc_aliases`，避免与其他序列化字段冲突）

#### 属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `schema` | `Record<string, any>` | JSON Schema 对象（必填） |
| `method` | `"jsonMode" \| "jsonSchema" \| "functionMode"` | 结构化输出方法（可选） |

#### `pipe<NewRunOutput>(coerceable): Runnable`

这是 `StructuredPrompt` 最核心的方法，**覆盖**了父类 `Runnable.pipe()` 的行为：

```typescript
pipe<NewRunOutput>(
  coerceable: RunnableLike<ChatPromptValueInterface, NewRunOutput>
): Runnable<RunInput, Exclude<NewRunOutput, Error>, RunnableConfig> {
  // 情形 1：直接传入支持 withStructuredOutput 的 LLM
  if (isWithStructuredOutput(coerceable)) {
    return super.pipe(coerceable.withStructuredOutput(this.schema));
  }

  // 情形 2：传入绑定了配置的 LLM（RunnableBinding 包装）
  if (isRunnableBinding(coerceable) && isWithStructuredOutput(coerceable.bound)) {
    return super.pipe(
      new RunnableBinding({
        bound: coerceable.bound.withStructuredOutput(
          this.schema,
          ...(this.method ? [{ method: this.method }] : [])
        ),
        kwargs: coerceable.kwargs ?? {},
        config: coerceable.config,
        configFactories: coerceable.configFactories,
      })
    );
  }

  // 情形 3：不支持结构化输出，抛出错误
  throw new Error(
    `Structured prompts need to be piped to a language model that supports the "withStructuredOutput()" method.`
  );
}
```

**核心逻辑**：
1. 检测下游 Runnable 是否支持 `withStructuredOutput()` 方法
2. 若支持，自动调用 `withStructuredOutput(schema, options)` 配置结构化输出
3. 若不支持，抛出明确的错误信息，避免静默失败

#### 辅助判断函数

```typescript
// 检查对象是否有 withStructuredOutput 方法
function isWithStructuredOutput(x: unknown): x is {
  withStructuredOutput: (...arg: unknown[]) => Runnable;
}

// 检查是否为 RunnableBinding（通过 lc_id 判断）
function isRunnableBinding(x: unknown): x is RunnableBinding<unknown, unknown> {
  return (
    typeof x === "object" &&
    x != null &&
    "lc_id" in x &&
    Array.isArray(x.lc_id) &&
    x.lc_id.join("/") === "langchain_core/runnables/RunnableBinding"
  );
}
```

#### 静态工厂方法

```typescript
static fromMessagesAndSchema<RunInput extends InputValues = any>(
  promptMessages: (...)[],
  schema: StructuredPromptInput["schema"],
  method?: "jsonMode" | "jsonSchema" | "functionMode"
): ChatPromptTemplate<RunInput, any>
```

**作用**：便捷创建方法，等价于 `StructuredPrompt.fromMessages(messages, { schema, method })`。

---

## 使用示例

### 基础用法

```typescript
import { z } from "zod";
import { zodToJsonSchema } from "zod-to-json-schema";
import { StructuredPrompt } from "@langchain/core/prompts";
import { ChatOpenAI } from "@langchain/openai";

const personSchema = z.object({
  name: z.string().describe("The person's name"),
  age: z.number().describe("The person's age"),
});

const prompt = StructuredPrompt.fromMessagesAndSchema(
  [
    ["system", "You are a helpful assistant."],
    ["human", "Extract the person info from: {text}"],
  ],
  zodToJsonSchema(personSchema)
);

const model = new ChatOpenAI({ model: "gpt-4o" });

// pipe() 会自动调用 model.withStructuredOutput(schema)
const chain = prompt.pipe(model);
const result = await chain.invoke({ text: "Alice is 30 years old." });
// result: { name: "Alice", age: 30 }
```

### 指定结构化输出方法

```typescript
const prompt = StructuredPrompt.fromMessagesAndSchema(
  [["human", "{question}"]],
  mySchema,
  "jsonSchema"  // 明确指定使用 JSON Schema 方式
);
```

### 与 RunnableBinding（带配置的 LLM）配合

```typescript
const model = new ChatOpenAI().bind({ temperature: 0 });
// model 是 RunnableBinding，StructuredPrompt.pipe() 能正确处理
const chain = prompt.pipe(model);
```

---

## 设计思路

1. **关注点分离**：`StructuredPrompt` 将"提示内容"和"输出格式约束"绑定在一起，使得链的用户无需手动记得调用 `withStructuredOutput()`，减少了出错的可能性。

2. **自动配置下游 LLM**：通过覆盖 `pipe()` 方法，实现了"携带元数据自动配置下游"的模式。这是一种控制反转（IoC）的应用：由提示模板决定 LLM 应该如何配置。

3. **RunnableBinding 的特殊处理**：当 LLM 已经被 `.bind()` 包装为 `RunnableBinding` 时，需要特殊处理（解包 → 应用 `withStructuredOutput` → 重新包装），保留原有的绑定配置。

4. **失败快速（Fail-Fast）**：若下游 Runnable 不支持结构化输出，立即抛出清晰的错误，而非在运行时产生难以调试的格式错误。

---

## 与其他文件的关系

| 关联文件 | 关系说明 |
|----------|----------|
| `prompts/chat.ts` | 继承 `ChatPromptTemplate`，获得完整的聊天提示功能 |
| `runnables/base.ts` | 使用 `Runnable`、`RunnableBinding`、`RunnableLike`；覆盖 `pipe()` 方法 |
| `runnables/config.ts` | 使用 `RunnableConfig` 类型 |
| `prompt_values.ts` | `pipe()` 接收 `ChatPromptValueInterface` 作为输入类型 |
