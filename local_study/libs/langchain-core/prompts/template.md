# template.ts — 模板解析与渲染引擎

## 文件概述

**文件路径**：`libs/langchain-core/src/prompts/template.ts`

该文件是提示模板系统的**底层引擎**，提供两种模板格式（f-string 和 mustache）的解析、插值和验证功能。它不包含任何类，只导出纯函数和类型，被提示模块中几乎所有文件所依赖。

---

## 核心类型

### `TemplateFormat`

```typescript
export type TemplateFormat = "f-string" | "mustache";
```

**说明**：标识模板字符串的格式。
- `"f-string"`：Python 风格，变量用 `{variableName}` 表示，`{{` / `}}` 为字面量大括号
- `"mustache"`：Mustache 风格，变量用 `{{variableName}}` 表示

---

### `ParsedTemplateNode`

```typescript
export type ParsedTemplateNode =
  | { type: "literal"; text: string }
  | { type: "variable"; name: string };
```

**说明**：模板解析后的节点类型，分两种：
- `literal`：字面量文本，直接输出
- `variable`：变量占位符，需要用实际值替换

```
"Hello, {name}! Today is {date}."
解析后 →
[
  { type: "literal", text: "Hello, " },
  { type: "variable", name: "name" },
  { type: "literal", text: "! Today is " },
  { type: "variable", name: "date" },
  { type: "literal", text: "." }
]
```

### `ParsedFStringNode`

```typescript
export type ParsedFStringNode = ParsedTemplateNode;
```

`ParsedTemplateNode` 的别名，语义上特指 f-string 解析节点。

---

## 核心函数详解

### `parseFString(template: string): ParsedTemplateNode[]`

**作用**：将 f-string 格式的模板字符串解析为节点数组。逻辑复刻自 Python 内置 `Formatter` 类的实现。

**规则**：
- `{{` → 字面量 `{`
- `}}` → 字面量 `}`
- `{name}` → 变量节点 `name`
- 单独的 `}` → 抛出错误 `"Single '}' in template."`
- 未闭合的 `{` → 抛出错误 `"Unclosed '{' in template."`

**示例**：
```typescript
parseFString("Hello {name}, you have {{1}} message.")
// 返回：
// [
//   { type: "literal", text: "Hello " },
//   { type: "variable", name: "name" },
//   { type: "literal", text: ", you have " },
//   { type: "literal", text: "{" },   // {{ 转义
//   { type: "literal", text: "1" },
//   { type: "literal", text: "}" },   // }} 转义
//   { type: "literal", text: " message." }
// ]
```

---

### `parseMustache(template: string): ParsedTemplateNode[]`

**作用**：将 Mustache 格式的模板字符串解析为节点数组，底层依赖 `mustache` 库。

**内部辅助函数** `mustacheTemplateToNodes`：
- `name` 类型节点 → 变量（支持 `a.b` 路径，取第一段作为变量名）
- `#`、`&`、`^`、`>` 类型节点 → 变量（sections、unescaped、inverted sections、partials）
- `#` 类型节点若有嵌套内容，递归处理子节点
- 其他类型 → 字面量

**HTML 转义处理**：通过 `mustache.escape = (text) => text` 禁用 HTML 转义，保持原始输出。

---

### `interpolateFString(template, values): string`

```typescript
export const interpolateFString = (template: string, values: InputValues) => {
  return parseFString(template).reduce((res, node) => {
    if (node.type === "variable") {
      if (node.name in values) {
        const stringValue = typeof values[node.name] === "string"
          ? values[node.name]
          : JSON.stringify(values[node.name]);
        return res + stringValue;
      }
      throw new Error(`(f-string) Missing value for input ${node.name}`);
    }
    return res + node.text;
  }, "");
};
```

**作用**：f-string 插值。遍历解析节点，将变量替换为实际值（非字符串值自动 `JSON.stringify`）。若变量缺失则抛出错误。

---

### `interpolateMustache(template, values): string`

```typescript
export const interpolateMustache = (template: string, values: InputValues) => {
  configureMustache();
  return mustache.render(template, values);
};
```

**作用**：Mustache 插值，直接委托给 `mustache.render()`。

---

### `renderTemplate(template, templateFormat, inputValues): string`

```typescript
export const renderTemplate = (
  template: string,
  templateFormat: TemplateFormat,
  inputValues: InputValues
) => {
  try {
    return DEFAULT_FORMATTER_MAPPING[templateFormat](template, inputValues);
  } catch (e) {
    const error = addLangChainErrorFields(e, "INVALID_PROMPT_INPUT");
    throw error;
  }
};
```

**作用**：统一入口，根据 `templateFormat` 选择对应的插值函数，并将错误标记为 `INVALID_PROMPT_INPUT` 类型。

---

### `parseTemplate(template, templateFormat): ParsedTemplateNode[]`

```typescript
export const parseTemplate = (template: string, templateFormat: TemplateFormat) =>
  DEFAULT_PARSER_MAPPING[templateFormat](template);
```

**作用**：统一解析入口，根据格式选择 `parseFString` 或 `parseMustache`。

---

### `checkValidTemplate(template, templateFormat, inputVariables)`

```typescript
export const checkValidTemplate = (
  template: MessageContent,
  templateFormat: TemplateFormat,
  inputVariables: string[]
) => { ... }
```

**作用**：模板有效性验证函数，在模板初始化时调用。

**验证逻辑**：
1. 检查 `templateFormat` 是否合法
2. 用每个 `inputVariable` 对应的虚拟值 `"foo"` 构造 `dummyInputs`
3. 尝试调用 `renderTemplate` 渲染，若抛出错误说明模板格式无效
4. 支持复杂内容（数组形式），分别验证文本和图片 URL 部分

**安全措施**：使用 `Object.fromEntries` 而非动态属性赋值来构建 `dummyInputs`，防止原型链污染（prototype pollution）。

---

## 映射表

```typescript
export const DEFAULT_FORMATTER_MAPPING: Record<TemplateFormat, Interpolator> = {
  "f-string": interpolateFString,
  mustache: interpolateMustache,
};

export const DEFAULT_PARSER_MAPPING: Record<TemplateFormat, Parser> = {
  "f-string": parseFString,
  mustache: parseMustache,
};
```

这两个映射表是策略模式（Strategy Pattern）的体现，通过键值映射实现不同格式的算法切换，便于将来扩展新的模板格式。

---

## 设计思路

1. **两种格式并存**：f-string 格式（`{var}`）和 Mustache 格式（`{{var}}`）满足不同用户偏好，f-string 更接近 Python 习惯，Mustache 更通用且支持复杂逻辑（循环、条件）。

2. **解析与渲染分离**：`parse*` 函数只负责词法分析，`interpolate*` 函数负责值替换，两者解耦，使得"提取变量名"（用于校验）和"执行替换"（用于格式化）可以独立复用。

3. **统一门面函数**：`renderTemplate` 和 `parseTemplate` 作为门面（Facade）隐藏了格式选择的细节，调用方无需关心底层是 f-string 还是 mustache。

4. **防御性安全编码**：`checkValidTemplate` 中使用 `Object.fromEntries` 防止原型链注入，体现了对安全的关注。

---

## 与其他文件的关系

| 关联文件 | 关系说明 |
|----------|----------|
| `prompts/prompt.ts` | `PromptTemplate` 使用 `parseTemplate`、`checkValidTemplate`、`renderTemplate` |
| `prompts/few_shot.ts` | `FewShotPromptTemplate` 使用 `checkValidTemplate`、`renderTemplate` |
| `prompts/image.ts` | `ImagePromptTemplate` 使用 `checkValidTemplate`、`renderTemplate` |
| `prompts/chat.ts` | 导入 `parseFString`、`parseMustache`、`TemplateFormat` 用于图片 URL 解析 |
| `prompts/dict.ts` | `DictPromptTemplate` 使用 `parseTemplate`、`renderTemplate` |
