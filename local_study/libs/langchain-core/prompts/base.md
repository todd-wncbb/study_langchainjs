# base.ts — 提示模板抽象基类

## 文件概述

**文件路径**：`libs/langchain-core/src/prompts/base.ts`

该文件定义了 LangChain 提示模板体系的**根基抽象层**。它提供了所有提示模板共用的类型定义、接口规范以及抽象基类 `BasePromptTemplate`。所有具体的提示模板类（如 `PromptTemplate`、`ChatPromptTemplate` 等）都直接或间接继承自本文件中的抽象类。

---

## 核心类型与接口

### `TypedPromptInputValues<RunInput>`

```typescript
export type TypedPromptInputValues<RunInput> = InputValues<
  StringWithAutocomplete<Extract<keyof RunInput, string>>
>;
```

**作用**：将泛型输入类型 `RunInput` 的字符串键映射为提示模板输入值类型。`StringWithAutocomplete` 提供自动补全支持，在保持类型安全的同时兼容任意字符串键。

---

### `Example`

```typescript
export type Example = Record<string, string>;
```

**作用**：表示少样本（few-shot）示例的数据结构，是一个键值均为字符串的纯对象。例：`{ input: "happy", output: "sad" }`。

---

### `BasePromptTemplateInput<InputVariables, PartialVariableName>`

```typescript
export interface BasePromptTemplateInput<
  InputVariables extends InputValues = any,
  PartialVariableName extends string = any,
> {
  inputVariables: Array<Extract<keyof InputVariables, string>>;
  outputParser?: BaseOutputParser;
  partialVariables?: PartialValues<PartialVariableName>;
}
```

**属性说明**：

| 属性 | 类型 | 说明 |
|------|------|------|
| `inputVariables` | `string[]` | 模板期望接收的变量名列表（必须项） |
| `outputParser` | `BaseOutputParser?` | 可选的输出解析器，用于解析 LLM 响应 |
| `partialVariables` | `PartialValues?` | 已预填充的部分变量，可为字符串或异步函数 |

---

## 核心抽象类

### `BasePromptTemplate<RunInput, RunOutput, PartialVariableName>`

```typescript
export abstract class BasePromptTemplate<
  RunInput extends InputValues = any,
  RunOutput extends BasePromptValueInterface = BasePromptValueInterface,
  PartialVariableName extends string = any,
>
  extends Runnable<RunInput, RunOutput>
  implements BasePromptTemplateInput
```

**继承关系**：继承自 `Runnable`，使提示模板可以直接作为 LCEL（LangChain Expression Language）链的一个步骤。

#### 类属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `lc_serializable` | `boolean` | 固定为 `true`，表示该类支持序列化 |
| `lc_namespace` | `string[]` | 命名空间为 `["langchain_core", "prompts", <类型>]` |
| `lc_attributes` | `SerializedFields` | 序列化属性（`partialVariables` 在此被设为 `undefined`，因 Python 端尚不支持） |
| `inputVariables` | `string[]` | 该模板所需的输入变量名数组 |
| `outputParser` | `BaseOutputParser?` | 可选输出解析器 |
| `partialVariables` | `PartialValues` | 已预设的部分变量 |
| `metadata` | `Record<string, unknown>?` | 用于追踪（tracing）的元数据 |
| `tags` | `string[]?` | 用于追踪的标签 |

#### 构造函数

```typescript
constructor(input: BasePromptTemplateInput) {
  super(input);
  const { inputVariables } = input;
  if (inputVariables.includes("stop")) {
    throw new Error(
      "Cannot have an input variable named 'stop', as it is used internally, please rename."
    );
  }
  Object.assign(this, input);
}
```

**注意**：构造函数会校验 `inputVariables` 中不能包含 `"stop"`，因为该名称在内部用于控制生成停止条件。

#### 抽象方法（子类必须实现）

```typescript
// 创建"部分填充"版本的模板
abstract partial(values: PartialValues): Promise<BasePromptTemplate<...>>;

// 将模板格式化为字符串
abstract format(values: TypedPromptInputValues<RunInput>): Promise<string>;

// 将模板格式化为 PromptValue 对象
abstract formatPromptValue(values: TypedPromptInputValues<RunInput>): Promise<RunOutput>;

// 返回标识该提示类型的字符串（如 "prompt"、"chat"）
abstract _getPromptType(): string;
```

#### 实例方法

##### `mergePartialAndUserVariables(userVariables)`

```typescript
async mergePartialAndUserVariables(
  userVariables: TypedPromptInputValues<RunInput>
): Promise<InputValues<...>>
```

**作用**：合并预设的 `partialVariables` 和用户传入的变量。对于函数类型的 `partialVariables`，会异步调用它们以获取值。用户提供的变量优先级高于预设变量（后者会被覆盖）。

**执行流程**：
1. 遍历 `this.partialVariables`
2. 若值为字符串，直接使用；若为函数，则异步调用得到字符串
3. 将 `partialValues` 与 `userVariables` 合并，用户变量优先

##### `invoke(input, options?)`

```typescript
async invoke(input: RunInput, options?: BaseCallbackConfig): Promise<RunOutput>
```

**作用**：作为 `Runnable` 的实现，使提示模板可以被 LCEL 链调用。内部调用 `formatPromptValue` 方法，并通过 `_callWithConfig` 附加追踪和回调支持。会将实例的 `metadata`/`tags` 与调用时传入的选项合并。

---

## 设计思路

1. **Runnable 集成**：通过继承 `Runnable`，提示模板成为 LCEL 链的一等公民，可直接用 `.pipe()` 连接后续处理步骤（如 LLM、输出解析器）。

2. **泛型类型安全**：三个泛型参数 `RunInput`、`RunOutput`、`PartialVariableName` 提供了完整的类型推导链，从输入变量名到最终输出值都可在编译时检查。默认值均为 `any` 以保持向后兼容。

3. **Partial 变量机制**：`partialVariables` 支持字符串（静态预填充）和函数（动态获取，如当前时间），这为模板的复用性提供了极大灵活性。

4. **抽象强制约束**：通过 `abstract` 方法确保每个具体子类都必须实现 `format`、`formatPromptValue`、`_getPromptType` 和 `partial`，保证接口一致性。

---

## 与其他文件的关系

| 关联文件 | 关系说明 |
|----------|----------|
| `prompt_values.ts` | 导入 `BasePromptValueInterface`，作为 `RunOutput` 的约束类型 |
| `runnables/base.ts` | 继承 `Runnable`，获得 LCEL 链能力 |
| `output_parsers/index.ts` | 可选地组合 `BaseOutputParser` |
| `callbacks/manager.ts` | 使用 `BaseCallbackConfig` 支持追踪回调 |
| `prompts/string.ts` | `BaseStringPromptTemplate` 继承本类 |
| `prompts/chat.ts` | `BaseChatPromptTemplate` 继承本类 |
| `prompts/image.ts` | `ImagePromptTemplate` 继承本类 |
| `prompts/pipeline.ts` | `PipelinePromptTemplate` 继承本类 |
