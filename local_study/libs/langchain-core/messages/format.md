# format.ts — 消息格式化输出

## 概述

`format.ts` 提供了将 `BaseMessage` 转换为人类可读字符串的功能，目前支持 `"pretty"` 格式。此功能通过 `BaseMessage.toFormattedString()` 方法对外暴露。

---

## 类型定义

```ts
export type MessageStringFormat = "pretty";
```

目前只有一种格式，设计为可扩展（未来可添加 `"markdown"`、`"json"` 等）。

---

## 核心函数

### `convertToFormattedString(message, format?)`

入口函数，根据 `format` 参数分发到具体的格式化器：

```ts
export function convertToFormattedString(
  message: BaseMessage,
  format: MessageStringFormat = "pretty"
): string {
  if (format === "pretty") return convertToPrettyString(message);
  return JSON.stringify(message);
}
```

`BaseMessage.toFormattedString(format?)` 方法直接调用此函数。

---

### `convertToPrettyString(message)`（内部函数）

生成带有视觉边框的格式化消息输出：

```
================================== Ai Message ==================================
Tool Calls:
  search (call_001)
 Call ID: call_001
  Args:
    query: LangChain
================================ Human Message =================================
请问 LangChain 是什么？
```

**格式规则**：
1. 标题行：80 个字符宽，`=` 填充两侧，类型名首字母大写。
2. 对于 `AIMessage`，若有 `tool_calls`，在内容前列出所有工具调用（名称、ID、参数）。
3. 对于 `ToolMessage`，若有 `name`，显示 `Name: <name>`。
4. 若 `content` 为非空字符串，在最后显示内容（带一行空白分隔）。

**生成标题行的逻辑**：

```ts
const title = ` ${message.type.charAt(0).toUpperCase() + message.type.slice(1)} Message `;
const sepLen = Math.floor((80 - title.length) / 2);
const sep = "=".repeat(sepLen);
const secondSep = title.length % 2 === 0 ? sep : `${sep}=`;  // 奇数长度补一个 "="
```

---

## 与其他文件的关系

| 依赖文件 | 用途 |
|----------|------|
| `base.ts` | `BaseMessage`（输入类型） |
| `ai.ts` | `AIMessage`（在格式化中检测 `tool_calls`） |
| `tool.ts` | `ToolMessage`（在格式化中显示 `name`） |

`format.ts` 被 `base.ts` 中的 `BaseMessage.toFormattedString` 方法引用。
