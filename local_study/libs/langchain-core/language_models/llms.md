# language_models/llms.ts — 传统 LLM 基类

## 文件概述

`llms.ts` 提供传统的"文本补全模型"（Text Completion LLM）基类 `BaseLLM`。与 `BaseChatModel` 不同，这类模型的接口是**字符串输入→字符串输出**，即接受一段文本 prompt，直接补全文本。

现代开发中 Chat Model 更常用，但传统 LLM API（如 GPT-3 Completions、部分开源模型的 completion 接口）仍使用此模式。

继承链：
```
Runnable
  └── BaseLangChain
        └── BaseLanguageModel
              └── BaseLLM    ← 本文件
                    └── LLM  ← 本文件（简化版）
```

---

## BaseLLM 类

### 抽象方法（子类必须实现）

#### `_llmType(): string`
返回唯一标识字符串，如 `"openai"`。

#### `_generate(prompts: string[], options, runManager?): Promise<LLMResult>`
核心推理，接收**字符串数组**（可批量），返回 `LLMResult`（`generations: Generation[][]`）。

### 可选实现

#### `_streamResponseChunks(input, options, runManager?): AsyncGenerator<GenerationChunk>`
流式输出，默认 throw，子类覆盖后自动获得流式能力。

### 主要公开方法

#### `invoke(input, options?): Promise<string>`

```
input → _convertInputToPromptValue → generatePrompt → generations[0][0].text
```

最简单的调用方式，返回第一个生成结果的文本。

#### `generate(prompts: string[], options?, callbacks?): Promise<LLMResult>`

批量生成入口，处理缓存：
1. 无缓存：`_generateUncached(prompts, ...)`
2. 有缓存：`_generateCached()` + 对 miss 的 prompts 调用 `_generateUncached()`
3. 将新结果写回缓存

#### `generatePrompt(promptValues[], options?, callbacks?): Promise<LLMResult>`

```typescript
// 将 PromptValue 列表转为字符串列表后调用 generate
const prompts = promptValues.map(v => v.toString());
return this.generate(prompts, options, callbacks);
```

---

## 流式迭代器（`_streamIterator`）

```typescript
async *_streamIterator(input, options?): AsyncGenerator<string>
```

流式输出实现：
- 如果 `_streamResponseChunks` 未覆盖 → 退化为 `yield this.invoke(input, options)`
- 否则：
  1. 配置 CallbackManager，发起 `handleLLMStart` 事件
  2. 迭代 `_streamResponseChunks`，每个 chunk 的 `text` 逐个 yield
  3. 聚合所有 chunk
  4. 调用 `handleLLMEnd`

同样检测 `hasStreamingHandler`，如有流式 handler 则透明流式。

---

## LLM 类（简化版）

```typescript
abstract class LLM<CallOptions> extends BaseLLM<CallOptions>
```

只需实现 `_call(prompt: string, options, runManager?): Promise<string>`，返回单条文本。内部 `_generate` 自动包装为 `LLMResult`：

```typescript
async _generate(prompts, options, runManager) {
  const generations = await Promise.all(
    prompts.map((p, i) => this._call(p, { ...options, promptIndex: i }, runManager)
      .then(text => [{ text }])
    )
  );
  return { generations };
}
```

适合只处理单条 prompt 的简单模型。

---

## `_flattenLLMResult(llmResult)`

工具方法，把含多个 prompt 的 `LLMResult` 拆分为多个单 prompt 的 `LLMResult` 数组，确保 callback 事件与 run 一一对应（只有第一个保留 llmOutput）。

---

## 与 BaseChatModel 的对比

| 特性 | BaseLLM | BaseChatModel |
|------|---------|---------------|
| 输入类型 | `string` | `BaseMessage[]` |
| 输出类型 | `string` | `BaseMessageChunk` |
| 批量处理 | `string[]` | `BaseMessage[][]` |
| 新事件协议 | 不支持 | 支持（`_streamChatModelEvents`）|
| 推荐程度 | 旧式 API | 当前主流 |

---

## 与其他文件的关系

| 文件 | 关系 |
|------|------|
| `language_models/base.ts` | 继承 `BaseLanguageModel` |
| `outputs.ts` | `LLMResult`, `Generation`, `GenerationChunk` |
| `callbacks/manager.ts` | `CallbackManagerForLLMRun`，`handleLLMStart/End` |
