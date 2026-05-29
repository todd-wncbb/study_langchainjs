# passthrough.ts — 透传 Runnable

**文件路径**: `libs/langchain-core/src/runnables/passthrough.ts`

## 概述

该文件实现了 `RunnablePassthrough`，这是一个**恒等变换** Runnable：输出等于输入，不做任何修改。它在 LCEL 链中起到"占位符"、"上下文保留"和"副作用执行"的作用。

---

## 辅助类型

```typescript
type RunnablePassthroughFunc<RunInput = any> =
  | ((input: RunInput) => void)
  | ((input: RunInput, config?: RunnableConfig) => void)
  | ((input: RunInput) => Promise<void>)
  | ((input: RunInput, config?: RunnableConfig) => Promise<void>);
```

可选的副作用函数，接受输入（和可选的配置），返回 `void` 或 `Promise<void>`。不允许修改输入。

---

## `RunnablePassthrough<RunInput>`

```typescript
export class RunnablePassthrough<RunInput = any>
  extends Runnable<RunInput, RunInput>  // 输入类型 = 输出类型
```

### 字段

```typescript
func?: RunnablePassthroughFunc<RunInput>;  // 可选的副作用函数
```

---

### `invoke` 方法

```typescript
async invoke(input: RunInput, options?): Promise<RunInput> {
  const config = ensureConfig(options);
  if (this.func) {
    await this.func(input, config);  // 先执行副作用
  }
  return this._callWithConfig(
    (input) => Promise.resolve(input),  // 恒等函数
    input,
    config
  );
}
```

**执行顺序**：
1. 若有 `func`，先执行副作用（如日志记录、缓存存储等）
2. 通过 `_callWithConfig` 执行恒等函数，确保回调追踪正常工作
3. 返回原始输入

---

### `transform` 流式方法

```typescript
async *transform(generator, options) {
  const config = ensureConfig(options);
  let finalOutput: RunInput | undefined;
  let finalOutputSupported = true;

  for await (const chunk of this._transformStreamWithConfig(
    generator,
    (input: AsyncGenerator<RunInput>) => input,  // 恒等生成器
    config
  )) {
    yield chunk;  // 每个 chunk 原样传递
    // 累积最终输出（用于副作用函数）
    if (finalOutputSupported) {
      try {
        finalOutput = concat(finalOutput, chunk);
      } catch {
        finalOutputSupported = false;
      }
    }
  }

  // 所有 chunks 传递完毕后，执行副作用
  if (this.func && finalOutput !== undefined) {
    await this.func(finalOutput, config);
  }
}
```

**流式特点**：
- 每个输入 chunk 立即传出（零延迟透传）
- 副作用函数在所有 chunks 处理完毕后才被调用（接收完整的合并输出）
- 使用 `_transformStreamWithConfig` 确保 `streamEvents` 等回调正常工作

---

### `assign` 静态方法

```typescript
static assign<RunInput extends Record<string, unknown>, RunOutput extends Record<string, unknown>>(
  mapping: RunnableMapLike<RunInput, RunOutput>
): RunnableAssign<RunInput, RunInput & RunOutput>
```

创建一个 `RunnableAssign`，将输入字典与 `mapping` 中各 Runnable 的输出合并。

这是 `RunnablePassthrough` 最常用的静态工厂方法：

```typescript
// 等价于 new RunnableAssign(new RunnableMap({ steps: mapping }))
const addSchema = RunnablePassthrough.assign({
  schema: async () => db.getTableInfo(),
});

// 在链中使用
const chain = RunnableSequence.from([
  addSchema,
  promptTemplate,
  llm,
]);
// 输入 { question: "..." } 经过 addSchema 变为 { question: "...", schema: "..." }
```

---

## 使用场景

### 1. 保留原始问题（最常见用法）

在 RAG 链中，当输入经过检索器处理后，需要同时保留原始问题和检索结果：

```typescript
const chain = RunnableSequence.from([
  {
    question: new RunnablePassthrough(),  // 原封不动传递字符串
    context: retriever,                   // 检索文档
  },
  prompt,
  llm,
  outputParser,
]);

// 输入是单个字符串 "What is X?"
// 经过 RunnableParallel 后变为:
// { question: "What is X?", context: [Document(...), ...] }
const response = await chain.invoke("What is X?");
```

### 2. 添加上下文字段（`assign` 用法）

```typescript
const sqlChain = RunnableSequence.from([
  RunnablePassthrough.assign({
    schema: async () => db.getTableInfo(),  // 从 DB 加载 schema
  }),
  // 此时输入变为 { question: "...", schema: "..." }
  PromptTemplate.fromTemplate("Schema: {schema}\nQuestion: {question}"),
  llm,
]);
```

### 3. 执行副作用（日志、缓存等）

```typescript
const loggingPassthrough = new RunnablePassthrough({
  func: (input) => {
    console.log("Chain input:", JSON.stringify(input));
  },
});
```

---

## `RunnablePassthrough` vs `RunnableAssign`

| 特性 | `RunnablePassthrough` | `RunnableAssign` |
|------|----------------------|------------------|
| 输出 | 与输入完全相同 | 输入 + 新键值对 |
| 副作用 | 支持（可选 `func`） | 不支持 |
| `assign` 静态方法 | 提供（创建 `RunnableAssign`） | 不适用 |
| 流式 | 零延迟透传 | 并行处理后合并 |

---

## 序列化

`lc_serializable = true` 且有 `lc_namespace = ["langchain_core", "runnables"]`，可以完整序列化和反序列化。
