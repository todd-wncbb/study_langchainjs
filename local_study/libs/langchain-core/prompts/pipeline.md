# pipeline.ts — 流水线提示模板

## 文件概述

**文件路径**：`libs/langchain-core/src/prompts/pipeline.ts`

该文件实现了 `PipelinePromptTemplate`，一种将多个提示模板按顺序串联的**组合提示模板**。前面模板的输出会作为后续模板的输入，最终由 `finalPrompt` 生成完整的提示。这种方式适合构建复杂、模块化的提示，每个子模板负责生成提示的一个独立部分。

---

## 核心类型

### `PipelinePromptParams<PromptTemplateType>`

```typescript
export type PipelinePromptParams<PromptTemplateType extends BasePromptTemplate> = {
  name: string;             // 该步骤输出值的名称（将注入后续模板）
  prompt: PromptTemplateType; // 该步骤的提示模板
};
```

**作用**：表示流水线中的一个步骤，`name` 是该步骤格式化结果的变量名，会在后续的提示中被引用。

### `PipelinePromptTemplateInput<PromptTemplateType>`

```typescript
export type PipelinePromptTemplateInput<PromptTemplateType extends BasePromptTemplate> =
  Omit<BasePromptTemplateInput, "inputVariables"> & {
    pipelinePrompts: PipelinePromptParams<PromptTemplateType>[];
    finalPrompt: PromptTemplateType;
  };
```

**说明**：省略了 `inputVariables`（由构造函数自动计算），增加了：
- `pipelinePrompts`：流水线步骤列表（按顺序执行）
- `finalPrompt`：最终合并所有步骤输出的提示模板

---

## 核心类

### `PipelinePromptTemplate<PromptTemplateType>`

```typescript
export class PipelinePromptTemplate<PromptTemplateType extends BasePromptTemplate>
  extends BasePromptTemplate
```

#### 属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `pipelinePrompts` | `PipelinePromptParams<PromptTemplateType>[]` | 流水线步骤列表 |
| `finalPrompt` | `PromptTemplateType` | 最终的组合提示模板 |

#### 构造函数

```typescript
constructor(input: PipelinePromptTemplateInput<PromptTemplateType>) {
  super({ ...input, inputVariables: [] });  // 先传空数组
  this.pipelinePrompts = input.pipelinePrompts;
  this.finalPrompt = input.finalPrompt;
  this.inputVariables = this.computeInputValues();  // 自动计算
}
```

**特点**：`inputVariables` 由 `computeInputValues()` 自动推算，无需手动指定。

#### `computeInputValues(): string[]`（受保护方法）

```typescript
protected computeInputValues() {
  // 所有流水线步骤的名称 = 中间变量集合
  const intermediateValues = this.pipelinePrompts.map(
    (pipelinePrompt) => pipelinePrompt.name
  );
  
  // 每个步骤所需的变量中，排除中间变量，剩余的才是"外部输入变量"
  const inputValues = this.pipelinePrompts
    .map((pipelinePrompt) =>
      pipelinePrompt.prompt.inputVariables.filter(
        (inputValue) => !intermediateValues.includes(inputValue)
      )
    )
    .flat();
  
  return [...new Set(inputValues)];  // 去重
}
```

**逻辑说明**：
- 每个步骤的输出（通过 `name` 标识）会成为后续步骤的输入
- 因此，若一个变量名同时出现在某步骤的 `inputVariables` 中，也出现在某个前置步骤的 `name` 中，则它是"内部中间变量"，不是外部输入
- `inputVariables` 应只包含无法从前置步骤获得、必须由用户提供的变量

**示例**：
```
步骤: introduction (需要: person)           → 输出名: "introduction"
步骤: example (需要: example_q, example_a) → 输出名: "example"
步骤: start (需要: input)                   → 输出名: "start"
最终: finalPrompt (需要: introduction, example, start)

intermediateValues = ["introduction", "example", "start"]
每步骤的外部需求:
  - introduction 步骤: ["person"]（"person" 不在 intermediateValues 中）
  - example 步骤: ["example_q", "example_a"]（均不在 intermediateValues 中）
  - start 步骤: ["input"]（不在 intermediateValues 中）
计算得: inputVariables = ["person", "example_q", "example_a", "input"]
```

#### `extractRequiredInputValues(allValues, requiredValueNames)`（受保护静态方法）

```typescript
protected static extractRequiredInputValues(
  allValues: InputValues,
  requiredValueNames: string[]
) {
  return requiredValueNames.reduce((requiredValues, valueName) => {
    requiredValues[valueName] = allValues[valueName];
    return requiredValues;
  }, {} as InputValues);
}
```

**作用**：从完整的值字典中只提取指定名称的值，返回子集。

#### `formatPipelinePrompts(values): Promise<InputValues>`（受保护方法）

这是核心的执行逻辑：

```typescript
protected async formatPipelinePrompts(values: InputValues): Promise<InputValues> {
  const allValues = await this.mergePartialAndUserVariables(values);
  
  // 按顺序执行每个步骤
  for (const { name: pipelinePromptName, prompt: pipelinePrompt } of this.pipelinePrompts) {
    // 提取该步骤需要的输入变量
    const pipelinePromptInputValues = PipelinePromptTemplate.extractRequiredInputValues(
      allValues,
      pipelinePrompt.inputVariables
    );
    
    // 执行格式化：ChatPromptTemplate 用 formatMessages，其他用 format
    if (pipelinePrompt instanceof ChatPromptTemplate) {
      allValues[pipelinePromptName] = await pipelinePrompt.formatMessages(
        pipelinePromptInputValues
      );
    } else {
      allValues[pipelinePromptName] = await pipelinePrompt.format(
        pipelinePromptInputValues
      );
    }
  }
  
  // 返回 finalPrompt 所需的变量子集
  return PipelinePromptTemplate.extractRequiredInputValues(
    allValues,
    this.finalPrompt.inputVariables
  );
}
```

**执行流程可视化**：
```
输入: { person: "Elon", example_q: "Car?", example_a: "Tesla", input: "Social?" }
  ↓
合并 partialVariables
  ↓
执行 introduction 步骤: format({ person: "Elon" })
  → allValues["introduction"] = "You are impersonating Elon."
  ↓
执行 example 步骤: format({ example_q: "Car?", example_a: "Tesla" })
  → allValues["example"] = "Q: Car?\nA: Tesla"
  ↓
执行 start 步骤: format({ input: "Social?" })
  → allValues["start"] = "Q: Social?\nA:"
  ↓
提取 finalPrompt 所需: { introduction: "...", example: "...", start: "..." }
  ↓
finalPrompt.format({ introduction, example, start }) → 最终提示字符串
```

#### `formatPromptValue(values)` 和 `format(values)`

```typescript
async formatPromptValue(values: InputValues) {
  return this.finalPrompt.formatPromptValue(
    await this.formatPipelinePrompts(values)
  );
}

async format(values: InputValues): Promise<string> {
  return this.finalPrompt.format(await this.formatPipelinePrompts(values));
}
```

两者都先调用 `formatPipelinePrompts` 获取最终模板的输入，再委托给 `finalPrompt`。

#### `partial(values)` 和 `serialize()`

- `partial(values)`: 返回新实例，减少 `inputVariables`，增加 `partialVariables`
- `serialize()`: **未实现**，调用时抛出 `"Not implemented."` 错误

---

## 完整使用示例

```typescript
import { PipelinePromptTemplate, PromptTemplate } from "@langchain/core/prompts";

const composedPrompt = new PipelinePromptTemplate({
  pipelinePrompts: [
    {
      name: "introduction",
      prompt: PromptTemplate.fromTemplate("You are impersonating {person}."),
    },
    {
      name: "example",
      prompt: PromptTemplate.fromTemplate(
        "Here's an example:\nQ: {example_q}\nA: {example_a}"
      ),
    },
    {
      name: "start",
      prompt: PromptTemplate.fromTemplate("Now, do this for real!\nQ: {input}\nA:"),
    },
  ],
  finalPrompt: PromptTemplate.fromTemplate(
    "{introduction}\n\n{example}\n\n{start}"
  ),
});

// computeInputValues 自动计算出: ["person", "example_q", "example_a", "input"]
console.log(composedPrompt.inputVariables);

const formattedPrompt = await composedPrompt.format({
  person: "Elon Musk",
  example_q: "What's your favorite car?",
  example_a: "Tesla",
  input: "What's your favorite social media site?",
});
```

---

## 设计思路

1. **模块化提示构建**：将复杂提示分解为多个独立的子模板，每个子模板可以单独维护、测试和复用，最终通过 `finalPrompt` 组合。

2. **自动变量推算**：用户无需手动维护 `inputVariables` 列表，系统自动通过分析变量的"来源"（外部输入还是中间步骤产出）来确定哪些是外部依赖。

3. **支持异构模板类型**：`ChatPromptTemplate` 和普通 `PromptTemplate` 都可以作为流水线步骤，前者用 `formatMessages`，后者用 `format`，统一处理。

4. **序列化未实现**：由于流水线结构的复杂性，序列化暂未实现，这是一个已知的限制。

---

## 与其他文件的关系

| 关联文件 | 关系说明 |
|----------|----------|
| `prompts/base.ts` | 继承 `BasePromptTemplate` |
| `prompts/chat.ts` | 步骤中检测 `ChatPromptTemplate` 时调用 `formatMessages` |
| `prompts/serde.ts` | 引用 `SerializedBasePromptTemplate` 类型（虽然 `serialize()` 未实现） |
