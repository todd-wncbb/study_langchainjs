# image.ts — 图片提示模板

## 文件概述

**文件路径**：`libs/langchain-core/src/prompts/image.ts`

该文件定义了 `ImagePromptTemplate`，专门用于创建包含图片 URL 的提示模板。它支持在图片 URL 中嵌入变量（如动态生成的 URL），并将格式化结果包装为 `ImagePromptValue`，供多模态 LLM 调用。该模板通常不单独使用，而是作为 `_StringImageMessagePromptTemplate` 内部的一个子模板使用。

---

## 核心接口

### `ImagePromptTemplateInput<RunInput, PartialVariableName>`

```typescript
export interface ImagePromptTemplateInput<
  RunInput extends InputValues = any,
  PartialVariableName extends string = any,
> extends BasePromptTemplateInput<RunInput, PartialVariableName> {
  template: Record<string, unknown>;     // 图片模板对象（含 url 等字段）
  templateFormat?: TemplateFormat;       // 模板格式，默认 "f-string"
  validateTemplate?: boolean;           // 是否验证，默认 true
  additionalContentFields?: ContentBlock; // 附加内容字段
}
```

**`template` 的典型结构**：
```typescript
// 仅 URL
{ url: "https://example.com/image_{id}.png" }

// URL + 细节级别
{ url: "{imageUrl}", detail: "high" }
```

---

## 核心类

### `ImagePromptTemplate<RunInput, PartialVariableName>`

```typescript
export class ImagePromptTemplate<
  RunInput extends InputValues = any,
  PartialVariableName extends string = any,
> extends BasePromptTemplate<RunInput, ImagePromptValue, PartialVariableName>
```

**继承关系**：直接继承 `BasePromptTemplate`（而非 `BaseStringPromptTemplate`），因为其输出类型为 `ImagePromptValue` 而非 `StringPromptValueInterface`。

**命名空间**：`["langchain_core", "prompts", "image"]`

#### 类属性

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `template` | `Record<string, unknown>` | — | 图片模板对象 |
| `templateFormat` | `TemplateFormat` | `"f-string"` | 模板格式 |
| `validateTemplate` | `boolean` | `true` | 是否在初始化时验证 |
| `additionalContentFields` | `ContentBlock?` | `undefined` | 附加到内容块的额外字段 |

#### 构造函数

```typescript
constructor(input: ImagePromptTemplateInput<RunInput, PartialVariableName>) {
  super(input);
  this.template = input.template;
  this.templateFormat = input.templateFormat ?? this.templateFormat;
  this.validateTemplate = input.validateTemplate ?? this.validateTemplate;
  this.additionalContentFields = input.additionalContentFields;

  if (this.validateTemplate) {
    // 将 template 包装为 MessageContent 数组格式进行验证
    checkValidTemplate(
      [{ type: "image_url", image_url: this.template }] as unknown as MessageContent,
      this.templateFormat,
      totalInputVariables
    );
  }
}
```

**验证方式**：将 `template` 包装为 `{ type: "image_url", image_url: template }` 的内容块格式，借助 `checkValidTemplate` 验证其中的 URL 模板字符串。

#### `_getPromptType(): "prompt"`

返回 `"prompt"`（与 `PromptTemplate` 相同，符合语义）。

#### `partial(values): Promise<ImagePromptTemplate>`

**作用**：预填充部分变量，返回新实例。

#### `format<FormatOutput>(values): Promise<FormatOutput>`

```typescript
async format<FormatOutput = ImageContent>(
  values: TypedPromptInputValues<RunInput>
): Promise<FormatOutput> {
  const formatted: Record<string, any> = {};
  for (const [key, value] of Object.entries(this.template)) {
    if (typeof value === "string") {
      // 对字符串值进行模板替换
      formatted[key] = renderTemplate(value, this.templateFormat, values);
    } else {
      // 非字符串值（如 boolean、number）直接保留
      formatted[key] = value;
    }
  }
  const url = values.url || formatted.url;
  const detail = values.detail || formatted.detail;
  
  if (!url) throw new Error("Must provide either an image URL.");
  if (typeof url !== "string") throw new Error("url must be a string.");
  
  const output: ImageContent = { url };
  if (detail) output.detail = detail;
  return output as FormatOutput;
}
```

**执行逻辑**：
1. 遍历 `template` 对象的所有字段
2. 对字符串值执行模板变量替换，非字符串值直接保留
3. 从格式化结果或输入值中获取 `url`（用户直接传入优先）和 `detail`
4. 返回 `ImageContent` 对象：`{ url: string, detail?: "auto" | "low" | "high" }`

#### `formatPromptValue(values): Promise<ImagePromptValue>`

```typescript
async formatPromptValue(values: TypedPromptInputValues<RunInput>): Promise<ImagePromptValue> {
  const formattedPrompt = await this.format(values);
  return new ImagePromptValue(formattedPrompt);
}
```

将 `format()` 的结果包装为 `ImagePromptValue` 对象（符合 `Runnable` 输出协议）。

---

## 使用场景与示例

### 场景 1：动态图片 URL

```typescript
const imagePrompt = new ImagePromptTemplate({
  template: { url: "https://cdn.example.com/images/{imageId}.jpg" },
  inputVariables: ["imageId"],
});

const result = await imagePrompt.format({ imageId: "photo123" });
// { url: "https://cdn.example.com/images/photo123.jpg" }
```

### 场景 2：作为多模态消息的一部分（通过 chat.ts 中的工厂方法间接创建）

```typescript
const humanMessage = HumanMessagePromptTemplate.fromTemplate([
  { text: "What do you see in this image?" },
  { image_url: "https://example.com/{imageFile}" },
]);
// 内部会自动创建 ImagePromptTemplate 处理 image_url 部分
```

### 场景 3：带细节级别

```typescript
const imagePrompt = new ImagePromptTemplate({
  template: { url: "{imageUrl}", detail: "high" },
  inputVariables: ["imageUrl"],
});

const result = await imagePrompt.format({ imageUrl: "https://..." });
// { url: "https://...", detail: "high" }
```

---

## 设计思路

1. **专职化模板**：`ImagePromptTemplate` 专注于处理图片 URL，不继承字符串模板的 `format(): Promise<string>` 接口，而是返回 `ImageContent` 对象，保持类型语义清晰。

2. **组合使用**：该类的主要用途是作为 `_StringImageMessagePromptTemplate` 的子模板（在 `chat.ts` 中），而不是直接用于最终的提示构建。这体现了组合优于继承的设计理念。

3. **模板对象而非字符串**：`template` 是 `Record<string, unknown>` 对象，而非单一字符串，因为图片内容可能包含多个字段（`url`、`detail`），这比单纯的 URL 字符串更具扩展性。

4. **`additionalContentFields` 扩展点**：允许附加任意额外字段到内容块，为将来的扩展（如新的图片参数）预留了空间。

---

## 与其他文件的关系

| 关联文件 | 关系说明 |
|----------|----------|
| `prompts/base.ts` | 继承 `BasePromptTemplate`，固化 `RunOutput` 为 `ImagePromptValue` |
| `prompts/template.ts` | 使用 `checkValidTemplate`、`renderTemplate` |
| `prompt_values.ts` | 使用 `ImagePromptValue`、`ImageContent` |
| `prompts/chat.ts` | `_StringImageMessagePromptTemplate.fromTemplate` 处理图片项时创建 `ImagePromptTemplate`；`format()` 方法处理多模态内容时检测并调用此类 |
| `messages/index.ts` | 使用 `ContentBlock` 类型用于 `additionalContentFields` |
