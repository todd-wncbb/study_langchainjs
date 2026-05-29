# dict.ts — 字典提示模板

## 文件概述

**文件路径**：`libs/langchain-core/src/prompts/dict.ts`

该文件实现了 `DictPromptTemplate`，一个将整个**字典对象（Record）**作为模板的提示模板。它支持对嵌套对象和数组中的字符串值进行模板变量替换，输出仍为字典对象（而非字符串）。主要用于多模态消息内容中，表示任意结构的内容块。

---

## 核心类

### `DictPromptTemplate<RunInput, RunOutput>`

```typescript
export class DictPromptTemplate<
  RunInput extends InputValues = InputValues,
  RunOutput extends Record<string, unknown> = Record<string, unknown>,
> extends Runnable<TypedPromptInputValues<RunInput>, RunOutput>
```

**注意**：该类直接继承 `Runnable`，而非 `BasePromptTemplate`，因为其输出是字典对象而非标准的 `PromptValue`。

**命名空间**：`["langchain_core", "prompts", "dict"]`

#### 属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `template` | `Record<string, unknown>` | 字典模板对象，值中的字符串会进行变量替换 |
| `templateFormat` | `TemplateFormat` | 模板格式（默认 `"f-string"`） |
| `inputVariables` | `string[]` | 从模板中自动提取的输入变量名 |

#### 构造函数

```typescript
constructor(fields: {
  template: Record<string, unknown>;
  templateFormat?: TemplateFormat;
}) {
  const templateFormat = fields.templateFormat ?? "f-string";
  const inputVariables = _getInputVariables(fields.template, templateFormat);
  super({ inputVariables, ...fields });
  this.template = fields.template;
  this.templateFormat = templateFormat;
  this.inputVariables = inputVariables;
}
```

**特点**：`inputVariables` 由 `_getInputVariables` 函数自动从 `template` 对象中提取，无需手动指定。

#### `format(values): Promise<RunOutput>`

```typescript
async format(values: TypedPromptInputValues<RunInput>): Promise<RunOutput> {
  return _insertInputVariables(this.template, values, this.templateFormat) as RunOutput;
}
```

**作用**：对 `template` 对象进行深度变量替换，返回替换后的字典对象。

#### `invoke(values): Promise<RunOutput>`

```typescript
async invoke(values: TypedPromptInputValues<InputValues>): Promise<RunOutput> {
  return await this._callWithConfig(this.format.bind(this), values, {
    runType: "prompt",
  });
}
```

作为 `Runnable` 实现，附加了回调支持。

---

## 内部辅助函数

### `_getInputVariables(template, templateFormat): string[]`

**作用**：递归遍历 `template` 对象，从所有字符串值中提取变量名。

```typescript
function _getInputVariables(
  template: Record<string, unknown>,
  templateFormat: TemplateFormat
): Array<Extract<keyof InputValues, string>>
```

**遍历逻辑**：
```
对象的每个值:
├── 字符串 → parseTemplate → 提取 variable 节点的 name
├── 数组 → 遍历数组元素:
│   ├── 字符串 → parseTemplate → 提取变量名
│   └── 对象 → 递归调用 _getInputVariables
└── 对象 → 递归调用 _getInputVariables
```

使用 `Set` 去重，确保每个变量名只出现一次。

**示例**：
```typescript
_getInputVariables({
  text: "Hello {name}",
  metadata: {
    source: "{source_url}",
    tags: ["{tag1}", "{tag2}"]
  }
}, "f-string")
// 返回: ["name", "source_url", "tag1", "tag2"]
```

---

### `_insertInputVariables(template, inputs, templateFormat): Record<string, unknown>`

**作用**：递归遍历 `template` 对象，将字符串值中的变量替换为实际输入值，其他类型的值保持不变。

```typescript
function _insertInputVariables(
  template: Record<string, unknown>,
  inputs: TypedPromptInputValues<InputValues>,
  templateFormat: TemplateFormat
): Record<string, unknown>
```

**替换逻辑**：
```
对象的每个键值对:
├── 值为字符串 → renderTemplate(value, templateFormat, inputs)
├── 值为数组 → 遍历数组元素:
│   ├── 字符串 → renderTemplate(...)
│   └── 对象 → 递归调用 _insertInputVariables
├── 值为对象 → 递归调用 _insertInputVariables
└── 其他类型（boolean, number, null...）→ 直接保留
```

**示例**：
```typescript
_insertInputVariables(
  { 
    text: "Hello {name}",
    metadata: { source: "{url}" }
  },
  { name: "Alice", url: "https://example.com" },
  "f-string"
)
// 返回: {
//   text: "Hello Alice",
//   metadata: { source: "https://example.com" }
// }
```

---

## 使用场景

### 场景 1：多模态消息中的任意内容块

在 `chat.ts` 的 `_StringImageMessagePromptTemplate.fromTemplate` 中，对于不是文本或图片的对象，会创建 `DictPromptTemplate`：

```typescript
// chat.ts 内部逻辑
} else if (typeof item === "object") {
  prompt.push(
    new DictPromptTemplate({
      template: item,
      templateFormat: additionalOptions?.templateFormat,
    })
  );
}
```

### 场景 2：直接创建结构化内容

```typescript
const dictTemplate = new DictPromptTemplate({
  template: {
    type: "document",
    text: "Summarize the following: {content}",
    metadata: { author: "{author}" }
  }
});

const result = await dictTemplate.format({
  content: "LangChain is a framework...",
  author: "AI"
});
// {
//   type: "document",
//   text: "Summarize the following: LangChain is a framework...",
//   metadata: { author: "AI" }
// }
```

---

## 设计思路

1. **字典输出而非字符串**：某些多模态内容块不是简单的文本，而是结构化的对象（如文档引用、工具调用等）。`DictPromptTemplate` 允许在这类结构化内容中使用模板变量，而不破坏其结构。

2. **递归处理嵌套结构**：`_getInputVariables` 和 `_insertInputVariables` 都支持深层嵌套对象和数组，使得复杂的内容块模板成为可能。

3. **直接继承 `Runnable`**：由于输出类型是字典而非标准 `PromptValue`，直接继承 `Runnable` 而非 `BasePromptTemplate` 是合理的选择，避免了不必要的类型强制转换。

4. **自动提取变量名**：构造时自动扫描模板提取 `inputVariables`，与 `PromptTemplate.fromTemplate` 的便利性一致。

---

## 与其他文件的关系

| 关联文件 | 关系说明 |
|----------|----------|
| `runnables/base.ts` | 直接继承 `Runnable`（而非 `BasePromptTemplate`） |
| `prompts/template.ts` | 使用 `parseTemplate`、`renderTemplate`、`TemplateFormat` |
| `prompts/chat.ts` | `_StringImageMessagePromptTemplate.fromTemplate` 处理普通对象时创建 `DictPromptTemplate`；`format()` 方法处理多模态内容时检测 `DictPromptTemplate` 实例 |
| `prompts/base.ts` | 使用 `TypedPromptInputValues` 类型 |
