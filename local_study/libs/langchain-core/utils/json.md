# json.ts — JSON 解析工具（支持部分 JSON）

## 概述

`utils/json.ts` 提供了从 Markdown 代码块中提取 JSON，以及解析**部分/不完整 JSON** 字符串的工具。在 LLM 流式输出场景中，模型可能还没有生成完整的 JSON 响应，这些工具可以容错地提取已生成的部分。

---

## 函数：`parseJsonMarkdown`

```typescript
export function parseJsonMarkdown(s: string, parser = parsePartialJson)
```

从 Markdown 格式的字符串中提取 JSON 内容。

**处理逻辑**：
1. 如果字符串不含 ` ``` `，直接调用 `parser` 解析整个字符串。
2. 找到第一个 ` ``` ` 后，检查紧跟的语言标识（`json\n`、`json`、或直接 `\n`），去掉语言标识前缀。
3. 找到结束的 ` ``` `，截取中间内容。
4. 调用 `parser` 解析提取出的内容。

**用途**：LLM 经常将 JSON 包裹在 Markdown 代码块中输出，如：
````
```json
{"key": "value"}
```
````

---

## 函数：`strictParsePartialJson(s: string): unknown`

一个**递归下降的部分 JSON 解析器**，是本模块的核心实现。

```typescript
export function strictParsePartialJson(s: string): unknown
```

**工作原理**：

首先尝试 `JSON.parse(s)` 快速路径；失败后进入手写解析器。

解析器维护一个 `pos` 游标（当前读取位置），包含以下内层函数：

| 函数 | 作用 |
|------|------|
| `skipWhitespace()` | 跳过空白字符 |
| `parseString()` | 解析带转义的 JSON 字符串（处理 `\n`、`\t`、`\uXXXX` 等） |
| `parseNumber()` | 解析整数/浮点数/科学计数法 |
| `parseValue()` | 分发到对应类型的解析器 |
| `parseArray()` | 解析数组，允许末尾截断 |
| `parseObject()` | 解析对象，允许末尾截断 |

**"部分"解析的关键**：
- 在 `parseArray` 中，如果 `pos >= buffer.length`（输入耗尽），直接返回已解析的部分数组，不要求看到 `]`。
- 在 `parseObject` 中，同理允许在 `}` 出现之前截断返回。
- 对于 `null`、`true`、`false`，使用 `"null".startsWith(buffer.substring(pos, pos+4))` 进行前缀匹配，允许只输入了前几个字符。

**示例**：
```typescript
strictParsePartialJson('{"name": "Alice", "ag')
// 返回：{ name: "Alice" }（未完成的键被忽略）

strictParsePartialJson('[1, 2, 3')
// 返回：[1, 2, 3]（缺少 ] 也能解析）
```

**错误处理**：对于明确的语法错误（如无效转义序列 `\x`、前导零 `0123`），会抛出带位置信息的错误，而不是容错。

---

## 函数：`parsePartialJson(s: string): any | null`

```typescript
export function parsePartialJson(s: string): any | null
```

`strictParsePartialJson` 的非抛出版本。解析失败时返回 `null` 而不是抛出异常，适合需要宽容处理的场景。

---

## 设计思路

### 为什么需要部分 JSON 解析？

在流式 LLM 场景中，模型一边生成文字一边发送数据。如果我们希望实时展示或处理模型生成的结构化数据（如函数调用参数），就需要在数据还不完整时进行解析。

### 严格模式 vs 宽容模式

- `strictParsePartialJson`：输入截断是允许的（部分），但语法错误（如非法转义）会抛出异常。
- `parsePartialJson`：任何情况下都不抛出，失败返回 `null`。

---

## 与其他文件的关系

- **`output_parsers/`**（间接）：JSON 输出解析器使用这些函数从 LLM 输出中提取结构化数据。
- **`utils/function_calling.ts`**（间接）：工具调用参数解析依赖 JSON 解析能力。
