# context.ts — 模板字符串格式化工具

## 概述

`utils/context.ts` 提供一个**标签模板函数**（Tagged Template Literal）`context`，用于创建格式整洁的多行字符串，自动处理缩进、转义字符和多行插值对齐。

---

## 函数：`context(strings, ...values): string`

```typescript
export function context(
  strings: TemplateStringsArray,
  ...values: unknown[]
): string
```

用法：
```typescript
import { context } from "@langchain/core/utils/context";

const role = "agent";
const prompt = context`
  You are an ${role}.
  Your task is to help users.
`;
// 返回："You are an agent.\nYour task is to help users."
```

---

## 处理步骤

1. **拼接原始字符串**：使用 `strings.raw` 获取未转义的字符串片段，处理以下转义序列：
   - `\\\n [ \t]*`：转义换行（行继续符），合并相邻行
   - `\\` `` ` ``：转义反引号
   - `\\$`：转义美元符
   - `\\{`：转义大括号

2. **插值对齐**（`alignValue`）：如果插入的值是多行字符串，自动检测当前行的缩进量，对插值的每一行添加相同缩进：
   ```typescript
   const items = "- Item 1\n- Item 2\n- Item 3";
   const message = context`
     Shopping list:
       ${items}
     End of list.
   `;
   // items 的每行都会对齐到 4 空格缩进
   ```

3. **去除公共缩进**（`stripIndent`）：找到所有非空行中最小的缩进量，从所有行中去除这个公共缩进。

4. **修剪首尾空白**：`result.trim()`

5. **处理 `\\n` 序列**：将字面上的 `\n` 替换为真正的换行符（用于在模板中显式插入换行）。

---

## 辅助函数

### `alignValue(value, precedingText): unknown`

从前置文本的最后一行提取缩进信息，对多行字符串值的每行添加相同缩进。

### `stripIndent(text): string`

计算所有内容行（有非空字符的行）的最小缩进量，并从所有行中移除这个公共前缀空白。

---

## 设计思路

在代码中写多行提示词时，为了保持代码缩进整洁，通常需要对模板字符串增加额外缩进，但这会导致实际字符串也包含不必要的前导空白。`context` 函数自动去除这些公共缩进，让代码和输出都保持整洁。

---

## 与其他文件的关系

此模块是独立的字符串工具，被导入 `load/import_map.ts`，在序列化映射中注册。主要供 LangChain 内部提示词构建和框架文档使用。
