# serde.ts — 提示模板序列化类型

## 文件概述

**文件路径**：`libs/langchain-core/src/prompts/serde.ts`

`serde` 是 "Serialization / Deserialization"（序列化/反序列化）的缩写。该文件**仅定义类型**（TypeScript 类型别名），不包含任何类或函数，为提示模板的持久化存储和网络传输提供了统一的数据格式规范。

---

## 核心类型

### `SerializedPromptTemplate`

```typescript
export type SerializedPromptTemplate = {
  _type?: "prompt";                    // 类型标识符
  input_variables: string[];           // 输入变量名列表
  template_format?: TemplateFormat;    // 模板格式（"f-string" 或 "mustache"）
  template?: MessageContent;           // 模板内容
};
```

**对应类**：`PromptTemplate`

**字段说明**：
- `_type`：可选的类型鉴别字段，固定为 `"prompt"`
- `input_variables`：使用下划线命名（snake_case），符合跨语言序列化惯例（与 Python LangChain 对齐）
- `template`：类型为 `MessageContent`（可以是字符串或内容块数组）
- `template_format`：对应 `PromptTemplate.templateFormat`

**用途示例（`PromptTemplate.serialize()` 的输出）**：
```json
{
  "_type": "prompt",
  "input_variables": ["name", "topic"],
  "template": "Hello {name}, tell me about {topic}.",
  "template_format": "f-string"
}
```

---

### `SerializedFewShotTemplate`

```typescript
export type SerializedFewShotTemplate = {
  _type: "few_shot";                        // 固定标识符（必填）
  input_variables: string[];               // 输入变量名列表
  examples: string | any[];                // 示例数据（字符串或数组）
  example_prompt?: SerializedPromptTemplate; // 示例格式化模板
  example_separator: string;               // 示例间分隔符
  prefix?: string;                         // 前缀文本
  suffix?: string;                         // 后缀文本
  template_format: TemplateFormat;         // 模板格式
};
```

**对应类**：`FewShotPromptTemplate`

**字段说明**：
- `_type`：必填（与 `SerializedPromptTemplate` 的可选不同），固定为 `"few_shot"`
- `examples`：使用 `exampleSelector` 的模板无法序列化，只支持静态 `examples`
- `example_prompt`：嵌套的 `SerializedPromptTemplate`，描述单个示例的格式
- `example_separator`：对应 `FewShotPromptTemplate.exampleSeparator`

**用途示例（`FewShotPromptTemplate.serialize()` 的输出）**：
```json
{
  "_type": "few_shot",
  "input_variables": ["adjective"],
  "examples": [
    { "input": "happy", "output": "sad" },
    { "input": "tall", "output": "short" }
  ],
  "example_prompt": {
    "_type": "prompt",
    "input_variables": ["input", "output"],
    "template": "Input: {input}\nOutput: {output}",
    "template_format": "f-string"
  },
  "example_separator": "\n\n",
  "prefix": "Give the antonym of every input",
  "suffix": "Input: {adjective}\nOutput:",
  "template_format": "f-string"
}
```

---

### `SerializedBasePromptTemplate`

```typescript
export type SerializedBasePromptTemplate =
  | SerializedFewShotTemplate
  | SerializedPromptTemplate;
```

**作用**：联合类型，代表所有可序列化的提示模板格式。可以通过 `_type` 字段区分具体类型：
- `_type === "few_shot"` → `SerializedFewShotTemplate`
- `_type === "prompt"` → `SerializedPromptTemplate`

**用途**：`PipelinePromptTemplate.serialize()` 的返回类型声明（虽然方法未实现）。

---

## 设计思路

1. **跨语言兼容的命名规范**：序列化格式使用 `snake_case`（如 `input_variables`、`template_format`），这与 Python LangChain 的 JSON 序列化格式保持一致，便于跨语言存储和迁移提示配置。

2. **类型鉴别（Discriminated Union）**：`_type` 字段作为类型鉴别符，配合 `SerializedBasePromptTemplate` 联合类型，实现类型安全的反序列化分发：
   ```typescript
   function deserialize(data: SerializedBasePromptTemplate) {
     if (data._type === "few_shot") {
       return FewShotPromptTemplate.deserialize(data);
     }
     return PromptTemplate.deserialize(data);
   }
   ```

3. **仅类型文件**：将序列化相关的类型抽取到独立文件中，避免循环依赖（`PromptTemplate` 和 `FewShotPromptTemplate` 都可以引用这些类型，而无需相互引用）。

4. **有限的序列化支持**：目前仅支持 `PromptTemplate` 和 `FewShotPromptTemplate` 的序列化，更复杂的模板（`ChatPromptTemplate`、`PipelinePromptTemplate`）依赖 LangChain 的通用 `Serializable` 机制，或暂未支持。

---

## 与其他文件的关系

| 关联文件 | 关系说明 |
|----------|----------|
| `prompts/prompt.ts` | `PromptTemplate.serialize()` 返回 `SerializedPromptTemplate`；`deserialize()` 接收该类型 |
| `prompts/few_shot.ts` | `FewShotPromptTemplate.serialize()` 返回 `SerializedFewShotTemplate`；`deserialize()` 接收该类型 |
| `prompts/pipeline.ts` | `PipelinePromptTemplate.serialize()` 的返回类型声明为 `SerializedBasePromptTemplate` |
| `prompts/template.ts` | 使用 `TemplateFormat` 类型 |
| `messages/index.ts` | 使用 `MessageContent` 类型（作为 `template` 字段的类型） |
