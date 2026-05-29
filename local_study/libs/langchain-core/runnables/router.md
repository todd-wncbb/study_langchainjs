# router.ts — 键名路由 Runnable

**文件路径**: `libs/langchain-core/src/runnables/router.ts`

## 概述

该文件实现了 `RouterRunnable`，提供基于**键名查找**的静态路由。与 `RunnableBranch` 的动态条件路由不同，`RouterRunnable` 根据输入中预定义的 `key` 字段选择要执行的 Runnable。

---

## 类型

### `RouterInput`

```typescript
export type RouterInput = {
  key: string;   // 路由键
  input: any;    // 实际传递给目标 Runnable 的输入
};
```

`RouterRunnable` 的输入格式是一个包含路由键和实际输入的对象，路由键用于在 `runnables` 字典中查找目标 Runnable，实际输入才是传递给目标的数据。

---

## `RouterRunnable<RunInput, RunnableInput, RunOutput>`

```typescript
export class RouterRunnable<
  RunInput extends RouterInput,
  RunnableInput,
  RunOutput,
> extends Runnable<RunInput, RunOutput>
```

### 核心字段

```typescript
runnables: Record<string, Runnable<RunnableInput, RunOutput>>;
```

键名到 Runnable 的字典映射，所有 Runnable 的输入和输出类型必须一致（同质路由）。

---

### `invoke` 方法

```typescript
async invoke(input: RunInput, options?) {
  const { key, input: actualInput } = input;
  const runnable = this.runnables[key];
  if (runnable === undefined) {
    throw new Error(`No runnable associated with key "${key}".`);
  }
  return runnable.invoke(actualInput, ensureConfig(options));
}
```

1. 解构输入，提取 `key` 和 `input`
2. 在字典中查找对应的 Runnable
3. 若不存在，抛出明确的错误信息
4. 用实际输入（而非整个 `RouterInput` 对象）调用目标 Runnable

---

### `batch` 方法

```typescript
async batch(inputs, options?, batchOptions?) {
  const keys = inputs.map(input => input.key);
  const actualInputs = inputs.map(input => input.input);
  
  // 验证所有 key 都存在
  const missingKey = keys.find(key => this.runnables[key] === undefined);
  if (missingKey !== undefined) {
    throw new Error("One or more keys do not have a corresponding runnable.");
  }
  
  const runnables = keys.map(key => this.runnables[key]);
  
  // 按 maxConcurrency 分批执行（不同 key 可对应不同 Runnable）
  for (let i = 0; i < actualInputs.length; i += batchSize) {
    const batchPromises = actualInputs
      .slice(i, i + batchSize)
      .map((actualInput, j) => runnables[j].invoke(actualInput, optionsList[j]));
    batchResults.push(await Promise.all(batchPromises));
  }
  return batchResults.flat();
}
```

**注意**：批量调用时，不同输入可以路由到**不同的 Runnable**（如 `inputs[0]` 路由到 `runnables["A"]`，`inputs[1]` 路由到 `runnables["B"]`），这与 `RunnableMap.batch` 完全不同。

批量调用并未使用 `batch` 方法调用各自的 Runnable，而是逐个调用 `invoke`，这意味着无法充分利用同质批量优化。

---

### `stream` 方法

```typescript
async stream(input: RunInput, options?) {
  const { key, input: actualInput } = input;
  const runnable = this.runnables[key];
  if (runnable === undefined) {
    throw new Error(`No runnable associated with key "${key}".`);
  }
  return runnable.stream(actualInput, options);
}
```

直接委托给目标 Runnable 的 `stream` 方法，支持流式输出。

---

## 使用场景

```typescript
import { RouterRunnable, RunnableLambda } from "@langchain/core/runnables";

const router = new RouterRunnable({
  runnables: {
    toUpperCase: RunnableLambda.from((text: string) => text.toUpperCase()),
    reverseText: RunnableLambda.from((text: string) =>
      text.split("").reverse().join("")
    ),
    sentiment: sentimentAnalysisPipeline,
  },
});

// 路由到 reverseText
const result1 = await router.invoke({ key: "reverseText", input: "Hello World" });
// "dlroW olleH"

// 路由到 toUpperCase
const result2 = await router.invoke({ key: "toUpperCase", input: "Hello World" });
// "HELLO WORLD"
```

---

## `RouterRunnable` vs `RunnableBranch` 对比

| 特性 | `RouterRunnable` | `RunnableBranch` |
|------|-----------------|------------------|
| 路由方式 | 键名查找（O(1)） | 条件顺序评估（O(n)） |
| 输入格式 | `{ key, input }` 必须包含路由信息 | 任意输入（条件从输入中提取信息） |
| 分支可追加 | 可在 `runnables` 对象中动态添加 | 构建时固定 |
| 可追踪性 | 目标 Runnable 的追踪（无条件追踪） | 条件和分支都有独立追踪 |
| 序列化 | 支持 | 支持 |
| 适用场景 | 工具路由、动态派发 | 基于内容的分类路由 |

---

## 限制

1. 所有 Runnable 的输入类型（`RunnableInput`）和输出类型（`RunOutput`）必须相同，不支持异构路由。
2. `batch` 方法的实现不够高效：对同一 key 的多个输入，不会合并为一次 `batch` 调用。
3. 没有默认 Runnable：键不存在时直接抛出错误（与 `RunnableBranch` 有默认分支不同）。
