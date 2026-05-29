# string.ts — 字符串提示模板基类

## 文件概述

**文件路径**：`libs/langchain-core/src/prompts/string.ts`

该文件极为简洁，只定义了一个抽象类 `BaseStringPromptTemplate`。它是所有**输出纯文本字符串**的提示模板的直接父类，在 `BasePromptTemplate` 和具体实现类（如 `PromptTemplate`、`FewShotPromptTemplate`）之间提供了一个专属的中间层。

---

## 核心抽象类

### `BaseStringPromptTemplate<RunInput, PartialVariableName>`

```typescript
export abstract class BaseStringPromptTemplate<
  RunInput extends InputValues = any,
  PartialVariableName extends string = any,
> extends BasePromptTemplate<
  RunInput,
  StringPromptValueInterface,
  PartialVariableName
>
```

**继承关系**：
```
Runnable
  └── BasePromptTemplate<RunInput, StringPromptValueInterface, PartialVariableName>
        └── BaseStringPromptTemplate  (本类)
              ├── PromptTemplate
              └── FewShotPromptTemplate
```

**泛型约束固化**：该类将父类 `BasePromptTemplate` 的 `RunOutput` 泛型参数固化为 `StringPromptValueInterface`，明确表示该分支的所有子类都输出字符串类型的提示值。

#### 实现方法

##### `formatPromptValue(values)`

```typescript
async formatPromptValue(
  values: TypedPromptInputValues<RunInput>
): Promise<StringPromptValueInterface> {
  const formattedPrompt = await this.format(values);
  return new StringPromptValue(formattedPrompt);
}
```

**作用**：这是该类提供的唯一具体实现。它的逻辑是：
1. 调用抽象方法 `this.format(values)`（由子类实现），得到格式化后的字符串
2. 将字符串包装为 `StringPromptValue` 对象并返回

这样，子类只需专注于实现 `format()` 方法（字符串逻辑），无需重复实现 `formatPromptValue()` 的包装逻辑。

---

## 设计思路

`BaseStringPromptTemplate` 体现了一种典型的**模板方法模式（Template Method Pattern）**：

- **父类（`BasePromptTemplate`）** 定义了算法骨架：`invoke()` → `formatPromptValue()` → （结果传给链下游）
- **中间类（`BaseStringPromptTemplate`）** 实现了 `formatPromptValue()`，但将核心逻辑委托给抽象的 `format()` 方法
- **具体子类（`PromptTemplate`、`FewShotPromptTemplate`）** 只需实现 `format()` 即可获得完整功能

这种分层设计有效减少了代码重复，同时保持了清晰的职责分离：字符串格式化逻辑 (`format`) 与提示值包装逻辑 (`formatPromptValue`) 解耦。

另外，通过固化 `RunOutput = StringPromptValueInterface`，TypeScript 类型系统可以在编译期保证：使用字符串提示模板的链，其上游输出类型是可预测的。

---

## 与其他文件的关系

| 关联文件 | 关系说明 |
|----------|----------|
| `prompts/base.ts` | 继承 `BasePromptTemplate`，固化 `RunOutput` 为字符串类型 |
| `prompt_values.ts` | 使用 `StringPromptValueInterface` 和 `StringPromptValue` 来包装格式化结果 |
| `prompts/prompt.ts` | `PromptTemplate` 继承本类，实现 f-string / mustache 格式化 |
| `prompts/few_shot.ts` | `FewShotPromptTemplate` 继承本类，实现少样本提示格式化 |
| `prompts/chat.ts` | `BaseMessageStringPromptTemplate` 持有本类的实例作为 `prompt` 属性 |
