# outputs.ts — LLM 输出类型定义

## 概述

`outputs.ts` 定义了 LLM（Language Model）调用结果的核心数据结构，涵盖普通文本生成、流式生成和聊天消息生成三种类型。

---

## 常量

```typescript
export const RUN_KEY = "__run";
```

`LLMResult` 中存储运行元数据的特殊键（如 run ID），与普通输出字段区分。

---

## `Generation` 接口

```typescript
export interface Generation {
  text: string;                              // 生成的文本
  generationInfo?: Record<string, any>;      // 提供商特定的原始响应（如完成原因）
}
```

单次 LLM 生成的基本结构。`generationInfo` 可以包含 `finish_reason`、`logprobs` 等提供商特定信息。

---

## `GenerationChunk` 类

```typescript
export class GenerationChunk implements Generation {
  public text: string;
  public generationInfo?: Record<string, any>;

  concat(chunk: GenerationChunk): GenerationChunk {
    return new GenerationChunk({
      text: this.text + chunk.text,
      generationInfo: {
        ...this.generationInfo,
        ...chunk.generationInfo,
      },
    });
  }
}
```

流式生成的单个数据块，实现了 `concat` 方法，用于将多个 chunk 合并为完整响应（类似 `utils/stream.ts` 中的 `concat` 函数）。

---

## `LLMResult` 类型

```typescript
export type LLMResult = {
  generations: Generation[][];    // 每个输入的候选生成列表
  llmOutput?: Record<string, any>; // 提供商特定的输出（如 token 使用统计）
  [RUN_KEY]?: Record<string, any>; // 运行元数据
};
```

**二维数组的原因**：LLM 可以对单个 prompt 生成多个候选答案（通过 `n` 参数）：
- `generations[0]`：第一个 prompt 的候选列表
- `generations[0][0]`：第一个 prompt 的第一个候选

---

## `ChatGeneration` 接口

```typescript
export interface ChatGeneration extends Generation {
  message: BaseMessage;  // 包含结构化消息对象
}
```

聊天模型的生成结果，在普通 `text` 的基础上增加了完整的 `BaseMessage` 对象（包含 tool_calls、usage_metadata 等富信息）。

---

## `ChatGenerationChunk` 类

```typescript
export class ChatGenerationChunk extends GenerationChunk implements ChatGeneration {
  public message: BaseMessageChunk;

  concat(chunk: ChatGenerationChunk): ChatGenerationChunk {
    return new ChatGenerationChunk({
      text: this.text + chunk.text,
      generationInfo: { ...this.generationInfo, ...chunk.generationInfo },
      message: this.message.concat(chunk.message),  // 委托给 BaseMessageChunk.concat
    });
  }
}
```

聊天模型流式输出的单个数据块。`concat` 同时合并文本和消息内容（工具调用、思考内容等）。

---

## `ChatResult` 接口

```typescript
export interface ChatResult {
  generations: ChatGeneration[];
  llmOutput?: Record<string, any>;
}
```

聊天模型的单次调用结果（相对 `LLMResult` 更简化）。

---

## 设计思路

`Generation` 和 `ChatGeneration` 的分层设计使同一套缓存机制可以同时支持文本 LLM 和聊天模型，同时 `ChatGeneration` 保留了结构化消息对象的富信息。

流式版本（`GenerationChunk`、`ChatGenerationChunk`）的 `concat` 方法设计与 `utils/stream.ts` 中的 `concat` 函数配合，支持流式数据的逐步累积。

---

## 与其他文件的关系

- **`messages/base.ts`**：`BaseMessage`、`BaseMessageChunk` 类型来源。
- **`caches/index.ts`**：`BaseCache<Generation[]>` 缓存 `Generation` 列表。
- **`language_models/base.ts`**（间接）：LLM 调用返回 `LLMResult`，聊天模型返回 `ChatResult`。
