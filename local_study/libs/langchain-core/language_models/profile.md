# language_models/profile.ts — 模型能力描述

## 文件概述

`profile.ts` 定义了 `ModelProfile` 接口，用于声明一个语言模型支持哪些功能和输入/输出模态。这是一个**纯类型定义文件**，没有运行时代码。

`BaseLanguageModel.profile` getter 默认返回 `{}`，各具体 model 类可覆盖此 getter 返回实际能力描述。

---

## ModelProfile 接口

```typescript
interface ModelProfile {
  // 输入约束
  maxInputTokens?: number;     // 上下文窗口大小（输入 token 上限）
  
  // 多模态输入
  imageInputs?: boolean;        // 支持图像输入
  imageUrlInputs?: boolean;     // 支持 URL 图像（而非嵌入数据）
  pdfInputs?: boolean;          // 支持 PDF 文档输入
  audioInputs?: boolean;        // 支持音频输入
  videoInputs?: boolean;        // 支持视频输入
  imageToolMessage?: boolean;   // 工具返回值可以含图像
  pdfToolMessage?: boolean;     // 工具返回值可以含 PDF
  
  // 输出约束
  maxOutputTokens?: number;     // 最大生成 token 数
  
  // 特殊输出能力
  reasoningOutput?: boolean;    // 支持 chain-of-thought / 推理输出
  imageOutputs?: boolean;       // 可生成图像
  audioOutputs?: boolean;       // 可生成音频
  videoOutputs?: boolean;       // 可生成视频
  
  // 工具与结构化输出
  toolCalling?: boolean;        // 支持 function/tool calling
  toolChoice?: boolean;         // 支持 tool_choice 控制（强制/禁止/指定工具）
  structuredOutput?: boolean;   // 支持 withStructuredOutput()
}
```

所有字段均为可选，未声明的字段表示未知或不支持。

---

## 使用场景

```typescript
// 具体模型实现示例
class ChatOpenAI extends BaseChatModel {
  get profile(): ModelProfile {
    return {
      maxInputTokens: 128000,
      imageInputs: true,
      imageUrlInputs: true,
      toolCalling: true,
      toolChoice: true,
      structuredOutput: true,
    };
  }
}

// 消费端检查能力
if (model.profile.toolCalling) {
  // 可以使用 bindTools
}
```

---

## 与其他文件的关系

| 文件 | 关系 |
|------|------|
| `language_models/base.ts` | `BaseLanguageModel.profile` getter 返回此类型 |
