# format.ts — 格式转换类型定义

## 概述

`utils/format.ts` 定义了两个通用的格式转换类型：`Converter<T, U>` 和 `ConverterPair<T, U>`。这些类型为消息内容块在不同提供商格式（OpenAI、Anthropic、Google 等）与 LangChain 内部标准格式之间的双向转换提供类型基础。

---

## 类型：`Converter<T, U>`

```typescript
export type Converter<T, U> = (input: T) => U;
```

单向转换函数类型。将类型 `T` 的数据转换为类型 `U`。

**用途示例**：
```typescript
// 将 OpenAI 格式转换为标准格式
const converter: Converter<OpenAIBlock, ContentBlock.Standard> = (block) => {
  return { type: "text", text: block.text };
};
```

---

## 类型：`ConverterPair<T, U>`

```typescript
export type ConverterPair<T, U> = {
  encode: Converter<T, U>;
  decode: Converter<U, T>;
};
```

双向转换函数对。包含：
- `encode`：从标准格式（T）转换到提供商格式（U）
- `decode`：从提供商格式（U）转换回标准格式（T）

**用途示例**：
```typescript
const openAIConverter: ConverterPair<ContentBlock.Standard, OpenAIBlock> = {
  encode: (standard) => ({ text: standard.text }),
  decode: (openai) => ({ type: "text", text: openai.text })
};
```

---

## 设计思路

这两个类型抽象了消息系统中普遍存在的格式转换模式。LangChain 支持多种 LLM 提供商，每个提供商的消息格式略有不同。通过 `ConverterPair`，可以为每个提供商注册一对 encode/decode 函数，实现格式的透明转换。

`encode` 的方向约定（内部标准格式 → 提供商格式）对应于将 LangChain 消息发送给 API 的场景；`decode` 的方向（提供商格式 → 内部格式）对应于解析 API 响应的场景。

---

## 与其他文件的关系

- **`messages/`**（间接）：消息内容块系统使用这些类型进行多提供商适配。
- **各提供商集成包**（如 `@langchain/openai`、`@langchain/anthropic`）：实现具体的 `ConverterPair` 实例。
