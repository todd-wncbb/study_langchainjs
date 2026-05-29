# memory.ts — 链式记忆抽象

## 概述

`memory.ts` 定义了 LangChain 链（Chain）记忆系统的抽象基类和相关工具函数。记忆（Memory）负责在链的多次调用之间保持状态，将历史对话或其他上下文注入到未来的链调用中。

---

## 类型别名

```typescript
export type InputValues = Record<string, any>;    // 输入值映射
export type OutputValues = Record<string, any>;   // 输出值映射
export type MemoryVariables = Record<string, any>; // 记忆变量映射
```

---

## 抽象类：`BaseMemory`

```typescript
export abstract class BaseMemory {
  abstract get memoryKeys(): string[];

  abstract loadMemoryVariables(values: InputValues): Promise<MemoryVariables>;

  abstract saveContext(
    inputValues: InputValues,
    outputValues: OutputValues
  ): Promise<void>;
}
```

### `memoryKeys: string[]`（抽象 getter）

记忆注入的变量名列表，例如 `["chat_history"]`。链在运行前通过这些键将记忆变量合并到输入中。

### `loadMemoryVariables(values): Promise<MemoryVariables>`

根据输入值加载记忆变量。通常忽略 `values` 参数，直接返回存储的历史对话。

### `saveContext(inputValues, outputValues): Promise<void>`

链运行完成后调用，将本次的输入和输出保存到记忆中，以备下次调用。

---

## 工具函数

### `getInputValue(inputValues, inputKey?): any`

```typescript
export const getInputValue = (inputValues: InputValues, inputKey?: string) => {
  const value = getValue(inputValues, inputKey);
  if (!value) {
    const keys = Object.keys(inputValues);
    throw new Error(
      `input values have ${keys.length} keys, you must specify an input key or pass only 1 key as input`
    );
  }
  return value;
};
```

从输入中提取目标值：
- 如果指定了 `inputKey`，使用该键
- 如果只有一个键，自动使用该键
- 否则抛出错误要求明确指定

### `getOutputValue(outputValues, outputKey?): any`

与 `getInputValue` 逻辑相同，但用于输出值。注意：`""` 空字符串也被视为有效输出值（`!value && value !== ""`）。

### `getPromptInputKey(inputs, memoryVariables): string`

```typescript
export function getPromptInputKey(
  inputs: Record<string, unknown>,
  memoryVariables: string[]
): string
```

从输入中排除记忆变量键和 `"stop"` 键，找到实际的用户输入键。要求有且仅有一个提示输入键，否则抛出错误。

---

## 设计思路

Memory 的职责是维护链的"状态"，实现对话历史等持久化效果。这套 API 的设计假设：
1. 每次链调用前，加载记忆变量并注入输入
2. 每次链调用后，保存当次的输入和输出

具体实现（如 `ConversationBufferMemory`、`ConversationSummaryMemory`）由下游包提供，此文件只定义抽象接口。

---

## 与其他文件的关系

- **`chat_history.ts`**：`BaseChatMessageHistory` 是 Memory 常用的存储后端。
- **`chains/`**（下游）：Chain 实现调用 `loadMemoryVariables` 和 `saveContext`。
