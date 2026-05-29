# prompt.ts — 基础文本提示模板

## 文件概述

**文件路径**：`libs/langchain-core/src/prompts/prompt.ts`

该文件实现了最基础、最常用的提示模板类 `PromptTemplate`。它支持 f-string 和 mustache 两种格式，可以从模板字符串自动提取变量名，并提供了部分填充（partial）和序列化/反序列化能力。此外，文件还定义了重要的类型推导工具类型，实现了从模板字符串到 TypeScript 类型的静态推断。

---

## 核心类型工具

### `ParamsFromFString<T extends string>`

```typescript
type ExtractTemplateParamsRecursive<T extends string, Result extends string[] = []> =
  T extends `${string}{${infer Param}}${infer Rest}`
    ? Param extends `${NonAlphanumeric}${string}`
      ? ExtractTemplateParamsRecursive<Rest, Result>
      : ExtractTemplateParamsRecursive<Rest, [...Result, Param]>
    : Result;

export type ParamsFromFString<T extends string> = {
  [Key in
    | ExtractTemplateParamsRecursive<T>[number]
    | (string & Record<never, never>)]: any;
};
```

**作用**：这是一个**高级 TypeScript 类型魔法**，通过递归的条件类型，在编译期从 f-string 模板字符串中静态提取变量名，生成对应的对象类型。

**工作原理**：
1. `ExtractTemplateParamsRecursive` 递归匹配 `{Param}` 模式
2. 排除以非字母数字字符（空格、制表符、引号、括号等）开头的参数（避免误识别 JS 对象字面量等）
3. 将所有提取到的参数名积累到 `Result` 数组
4. `ParamsFromFString` 将数组转换为对象类型

**示例**：
```typescript
type T = ParamsFromFString<"Hello {name}, you are {age} years old">;
// 推断为: { name: any; age: any; [x: string]: any }
```

---

### `ExtractedFStringParams<T, RunInput>`

```typescript
export type ExtractedFStringParams<T extends string, RunInput extends InputValues = Symbol> =
  RunInput extends Symbol ? ParamsFromFString<T> : RunInput;
```

**作用**：根据是否显式提供 `RunInput` 泛型参数来决定使用哪种类型：
- 若用户未指定（使用默认值 `Symbol` 哨兵类型），则自动从模板字符串推断
- 若用户明确指定了类型，则使用用户指定的类型

---

## 核心接口

### `PromptTemplateInput<RunInput, PartialVariableName, Format>`

```typescript
export interface PromptTemplateInput<
  RunInput extends InputValues = any,
  PartialVariableName extends string = any,
  Format extends TemplateFormat = TemplateFormat,
> extends BasePromptTemplateInput<RunInput, PartialVariableName> {
  template: MessageContent;          // 模板内容（字符串或复杂内容块数组）
  templateFormat?: Format;           // 格式，默认 "f-string"
  validateTemplate?: boolean;        // 是否在初始化时验证，默认 true
  additionalContentFields?: ContentBlock; // 复杂消息内容时的附加字段
}
```

---

## 核心类

### `PromptTemplate<RunInput, PartialVariableName>`

```typescript
export class PromptTemplate<RunInput extends InputValues = any, PartialVariableName extends string = any>
  extends BaseStringPromptTemplate<RunInput, PartialVariableName>
  implements PromptTemplateInput<RunInput, PartialVariableName>
```

**用途**：最基础的字符串提示模板，接受含有变量占位符的字符串，格式化时替换变量。

#### 类属性

| 属性 | 默认值 | 说明 |
|------|--------|------|
| `template` | — | 模板内容（`MessageContent`，通常为字符串） |
| `templateFormat` | `"f-string"` | 模板格式 |
| `validateTemplate` | `true` | 是否初始化时验证模板 |
| `additionalContentFields` | `undefined` | 多模态消息内容时的附加字段 |

#### 构造函数逻辑

```typescript
constructor(input: PromptTemplateInput<RunInput, PartialVariableName>) {
  super(input);
  // mustache 格式默认不验证（不支持验证）
  if (input.templateFormat === "mustache" && input.validateTemplate === undefined) {
    this.validateTemplate = false;
  }
  Object.assign(this, input);

  if (this.validateTemplate) {
    if (this.templateFormat === "mustache") {
      throw new Error("Mustache templates cannot be validated.");
    }
    // 合并 inputVariables 和 partialVariables 的键
    checkValidTemplate(this.template, this.templateFormat, totalInputVariables);
  }
}
```

**关键点**：Mustache 模板不支持验证（因为 mustache 的动态特性），若强制开启 `validateTemplate` 且格式为 mustache，会抛出错误。

#### 实例方法

##### `format(values): Promise<string>`

```typescript
async format(values: TypedPromptInputValues<RunInput>): Promise<string> {
  const allValues = await this.mergePartialAndUserVariables(values);
  return renderTemplate(this.template as string, this.templateFormat, allValues);
}
```

**作用**：核心格式化方法。先合并预设变量和用户变量，再调用 `renderTemplate` 进行实际替换。

#### 静态工厂方法

##### `fromTemplate(template, options?): PromptTemplate`

```typescript
static fromTemplate<RunInput extends InputValues = Symbol, T extends string = string>(
  template: T,
  options?: Omit<PromptTemplateInput<RunInput, string, TemplateFormat>, "template" | "inputVariables">
): PromptTemplate<ExtractedFStringParams<T, RunInput> | InputValues>
```

**作用**：最常用的创建方式。自动从模板字符串中解析 `inputVariables`，无需手动指定。

**重要的函数重载**：
- f-string 格式 → 返回类型带静态推断的变量类型 `ExtractedFStringParams<T, RunInput>`
- mustache 格式 → 返回类型为 `InputValues`（无法静态推断）

**示例**：
```typescript
// 自动推断类型
const prompt = PromptTemplate.fromTemplate("Say {foo} and {bar}");
// prompt 的类型为 PromptTemplate<{ foo: any; bar: any; ... }>

// 使用 mustache 格式
const mustachePrompt = PromptTemplate.fromTemplate(
  "Hello {{name}}!",
  { templateFormat: "mustache" }
);
```

##### `fromExamples(examples, suffix, inputVariables, exampleSeparator?, prefix?): PromptTemplate`

```typescript
static fromExamples(
  examples: string[],
  suffix: string,
  inputVariables: string[],
  exampleSeparator = "\n\n",
  prefix = ""
)
```

**作用**：从示例列表动态构建提示模板，将 `prefix`、示例和 `suffix` 用 `exampleSeparator` 连接成完整模板。

#### 其他方法

##### `partial(values): Promise<PromptTemplate>`

**作用**：预填充部分变量，返回新的 `PromptTemplate` 实例，剩余变量减少。支持渐进式填充。

```typescript
const prompt = PromptTemplate.fromTemplate("Hello {name}, today is {date}!");
const partial = await prompt.partial({ date: "Monday" });
const result = await partial.format({ name: "Alice" }); // "Hello Alice, today is Monday!"
```

##### `serialize(): SerializedPromptTemplate`

**作用**：将模板序列化为可存储/传输的 JSON 格式。若存在 `outputParser` 则抛出错误（不支持）。

##### `static async deserialize(data): Promise<PromptTemplate>`

**作用**：从序列化格式还原 `PromptTemplate` 实例。

---

## 设计思路

1. **类型安全的模板字符串**：`ParamsFromFString` 和 `ExtractedFStringParams` 实现了从字符串字面量到 TypeScript 类型的编译期推断，让用户在调用 `format()` 时能获得 IDE 自动补全和类型检查。这是 TypeScript 4.1+ 模板字面量类型的高级应用。

2. **工厂方法模式**：`fromTemplate` 和 `fromExamples` 提供了比构造函数更便捷的创建方式，自动处理变量提取等初始化逻辑。

3. **非破坏性的 partial**：`partial()` 方法返回新实例而非修改原实例，符合不可变（immutable）设计原则，原模板可继续安全使用。

4. **序列化支持**：`serialize()`/`deserialize()` 方法支持将模板保存到文件或数据库，并还原使用，便于持久化存储提示模板。

---

## 与其他文件的关系

| 关联文件 | 关系说明 |
|----------|----------|
| `prompts/string.ts` | 继承 `BaseStringPromptTemplate` |
| `prompts/template.ts` | 使用 `checkValidTemplate`、`parseTemplate`、`renderTemplate` |
| `prompts/serde.ts` | 使用 `SerializedPromptTemplate` 类型 |
| `prompts/chat.ts` | `_StringImageMessagePromptTemplate.fromTemplate` 内部创建 `PromptTemplate` |
| `prompts/few_shot.ts` | `FewShotPromptTemplate` 持有 `examplePrompt: PromptTemplate` |
| `prompts/pipeline.ts` | 可作为 `PipelinePromptTemplate` 的流水线步骤 |
