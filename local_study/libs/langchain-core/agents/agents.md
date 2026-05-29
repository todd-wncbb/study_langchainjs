# agents.ts — Agent 核心类型

## 概述

`agents.ts` 定义了 LangChain Agent 系统的三个基础类型，描述 Agent 在决策和执行过程中的动作和结果。

---

## 类型定义

### `AgentAction`

```typescript
export type AgentAction = {
  tool: string;                            // 要调用的工具名称
  toolInput: string | Record<string, any>; // 工具输入（字符串或对象）
  log: string;                             // Agent 的推理日志
};
```

表示 Agent 决定要执行的**一个工具调用**。

- `tool`：对应 `StructuredTool.name` 或 `DynamicTool.name`
- `toolInput`：工具的输入。字符串类型对应 `DynamicTool`；对象类型对应 `StructuredTool`
- `log`：包含 Agent 的推理过程文本（通常是 LLM 输出中的 "Thought:" 部分）

---

### `AgentFinish`

```typescript
export type AgentFinish = {
  returnValues: Record<string, any>; // 最终返回值（通常含 "output" 键）
  log: string;                       // Agent 的最终推理日志
};
```

表示 Agent 已完成任务，**不需要再调用工具**。

- `returnValues`：通常是 `{ output: "最终答案" }`
- `log`：包含 Agent 的推理过程文本

---

### `AgentStep`

```typescript
export type AgentStep = {
  action: AgentAction;  // 执行的动作
  observation: string;  // 工具执行的结果（字符串）
};
```

表示 Agent 的一次完整步骤：执行了某个动作，得到了某个观察结果。

**用途**：`AgentStep[]` 构成 Agent 的"中间步骤"历史，在下一次 LLM 调用时作为上下文传入。

---

## Agent 执行流程

```
初始输入
  ↓
LLM → AgentAction 或 AgentFinish
           ↓
      AgentAction → 执行工具 → 得到 observation → AgentStep
           ↓
      AgentFinish → 返回最终结果
```

循环直到返回 `AgentFinish`：
```typescript
while (true) {
  const output = await agent.plan(steps, inputs);
  if (output is AgentFinish) return output.returnValues;
  const observation = await tools[output.tool].invoke(output.toolInput);
  steps.push({ action: output, observation });
}
```

---

## 与其他文件的关系

- **`agents/`**（下游）：`AgentExecutor` 等 Agent 实现使用这些类型。
- **`tools/`**（间接）：`AgentAction.tool` 对应工具的名称，工具执行结果成为 `AgentStep.observation`。
