# branch.ts — 条件分支 Runnable

**文件路径**: `libs/langchain-core/src/runnables/branch.ts`

## 概述

该文件实现了 `RunnableBranch`，提供基于条件的动态路由能力。它类似于 if-else 结构：按顺序评估每个分支的条件，执行第一个条件为真的分支，若所有条件都不满足则执行默认分支。

---

## 类型定义

### `Branch<RunInput, RunOutput>`

```typescript
export type Branch<RunInput, RunOutput> = [
  Runnable<RunInput, boolean>,  // 条件：返回 boolean
  Runnable<RunInput, RunOutput>, // 动作：条件为 true 时执行
];
```

一个分支由两个 Runnable 组成的元组：条件判断器和动作执行器。

### `BranchLike<RunInput, RunOutput>`

```typescript
export type BranchLike<RunInput, RunOutput> = [
  RunnableLike<RunInput, boolean>,
  RunnableLike<RunInput, RunOutput>,
];
```

`Branch` 的宽泛版本，允许使用函数等 `RunnableLike` 类型，通过 `_coerceToRunnable` 自动转换。

---

## `RunnableBranch<RunInput, RunOutput>`

```typescript
export class RunnableBranch<RunInput = any, RunOutput = any>
  extends Runnable<RunInput, RunOutput>
```

### 核心字段

```typescript
branches: Branch<RunInput, RunOutput>[];  // 有序的条件-动作分支列表
default: Runnable<RunInput, RunOutput>;   // 默认分支（所有条件都不满足时执行）
```

---

### `from` 静态工厂方法

```typescript
static from<RunInput, RunOutput>(
  branches: [
    ...BranchLike<RunInput, RunOutput>[],
    RunnableLike<RunInput, RunOutput>,  // 最后一个是默认分支
  ]
)
```

接受一个数组，其中：
- 最后一个元素是**默认分支**（`RunnableLike`）
- 前面的元素都是**条件-动作对**（`BranchLike` 元组）

自动调用 `_coerceToRunnable` 转换所有元素，支持传入函数和对象。

**示例**：
```typescript
const branch = RunnableBranch.from([
  [
    (x: { topic: string }) => x.topic.toLowerCase().includes("anthropic"),
    anthropicChain,
  ],
  [
    (x: { topic: string }) => x.topic.toLowerCase().includes("langchain"),
    langChainChain,
  ],
  generalChain,  // 默认分支
]);
```

---

### `_invoke` 方法

```typescript
async _invoke(input, config?, runManager?) {
  let result;
  for (let i = 0; i < this.branches.length; i++) {
    const [condition, branchRunnable] = this.branches[i];
    const conditionValue = await condition.invoke(
      input,
      patchConfig(config, { callbacks: runManager?.getChild(`condition:${i + 1}`) })
    );
    if (conditionValue) {
      result = await branchRunnable.invoke(
        input,
        patchConfig(config, { callbacks: runManager?.getChild(`branch:${i + 1}`) })
      );
      break;
    }
  }
  if (!result) {
    result = await this.default.invoke(
      input,
      patchConfig(config, { callbacks: runManager?.getChild("branch:default") })
    );
  }
  return result;
}
```

**执行逻辑**：
1. 按顺序评估每个条件（`condition.invoke` 返回 `boolean`）
2. 第一个为真的条件对应的分支被执行
3. 若无条件满足，执行默认分支
4. 条件和分支的回调管理器使用描述性标签（`condition:1`、`branch:2`、`branch:default`），在 LangSmith 中可视化条件路由

**注意**：使用 `if (!result)` 判断，这意味着若分支返回 `null`、`undefined`、`0`、`""` 等 falsy 值，会被错误地判断为未执行，此时会触发默认分支。这是一个已知的边界情况。

---

### `invoke` 方法

```typescript
async invoke(input, config = {}) {
  return this._callWithConfig(this._invoke, input, config);
}
```

通过 `_callWithConfig` 统一处理回调上报（`handleChainStart`/`handleChainEnd`）。

---

### `_streamIterator` 流式实现

与 `_invoke` 逻辑相同，但使用 `stream` 替代 `invoke`：

```typescript
async *_streamIterator(input, config?) {
  // 先运行回调初始化
  const runManager = await callbackManager?.handleChainStart(...);
  
  let stream;
  for (let i = 0; i < this.branches.length; i++) {
    const [condition, branchRunnable] = this.branches[i];
    // 条件仍用 invoke（条件返回 boolean，无需流式）
    const conditionValue = await condition.invoke(input, ...);
    if (conditionValue) {
      stream = await branchRunnable.stream(input, ...);
      for await (const chunk of stream) {
        yield chunk;
        // 累积最终输出，用于 handleChainEnd
        finalOutput = concat(finalOutput, chunk);
      }
      break;
    }
  }
  
  if (stream === undefined) {
    // 所有条件都不满足，使用默认分支
    stream = await this.default.stream(input, ...);
    for await (const chunk of stream) { yield chunk; }
  }
  
  await runManager?.handleChainEnd(finalOutput ?? {});
}
```

---

## 与 `RunnableLambda` 的对比

| 特性 | `RunnableBranch` | `RunnableLambda` 中的条件逻辑 |
|------|------------------|-------------------------------|
| 条件评估 | 独立的 Runnable（有追踪） | 内嵌在函数中 |
| 可追踪性 | 每个条件/分支都有独立 run | 整体是一个 run |
| LCEL 集成 | 原生支持序列化 | 函数不可序列化 |
| 适用场景 | 多路由系统、可视化分支逻辑 | 简单条件、内部路由 |

## 与 `RouterRunnable` 的对比

| 特性 | `RunnableBranch` | `RouterRunnable` |
|------|------------------|------------------|
| 路由方式 | 条件函数（动态） | 键名查找（静态） |
| 分支描述 | `[condition, action]` 对 | `{ key: runnable }` 字典 |
| 输入形式 | 任意类型 | `{ key, input }` 对象 |

---

## 使用场景示例

```typescript
// 典型用法：根据分类结果路由到不同 chain
const fullChain = RunnableSequence.from([
  {
    topic: classificationChain,
    question: (input: { question: string }) => input.question,
  },
  RunnableBranch.from([
    [(x) => x.topic === "anthropic", anthropicChain],
    [(x) => x.topic === "langchain", langChainChain],
    generalChain,  // 默认
  ]),
]);
```
