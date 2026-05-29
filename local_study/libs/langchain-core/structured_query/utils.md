# structured_query/utils.ts 详解

## 概述

`structured_query/utils.ts` 是一个**纯工具函数文件**，为结构化查询系统提供类型检测和值转换工具。

这个文件解决了一个实际问题：LLM 返回的过滤值可能是字符串形式的数字（如 `"8.5"` 而非 `8.5`），因为 LLM 生成的 JSON 中所有值都是字符串。向量数据库的过滤条件通常需要精确的数值类型（`{ rating: { $gt: 8.5 } }` 中 `8.5` 必须是数字），因此需要在翻译阶段将字符串数字转换为实际数字。

---

## 工具函数详解

### `isObject` — 对象判断

```typescript
export function isObject(obj: any): obj is object {
  return obj && typeof obj === "object" && !Array.isArray(obj);
}
```

判断是否是普通对象（排除 `null`、数组）。在 `isFilterEmpty` 中使用，用于检查空过滤对象 `{}`。

---

### `isFilterEmpty` — 过滤器空值检查

```typescript
export function isFilterEmpty(
  filter: ((q: any) => any) | object | string | undefined
): filter is undefined {
  if (!filter) return true;
  if (typeof filter === "string" && filter.length > 0) return false;  // Milvus 字符串过滤器
  if (typeof filter === "function") return false;  // 函数过滤器
  return isObject(filter) && Object.keys(filter).length === 0;  // 空对象
}
```

**判断过滤器是否"为空"**（即无任何过滤条件）。支持三种不同类型的过滤器：
- 字符串过滤器（Milvus 风格）：非空字符串为非空
- 函数过滤器（FunctionalTranslator 风格）：存在函数即非空
- 对象过滤器（BasicTranslator 风格）：`{}` 为空，有键的对象为非空

这种设计让 `mergeFilters` 方法可以在**不知道过滤器具体类型**的情况下判断是否为空，实现了跨类型的通用判断。

---

### `isInt` — 整数检测

```typescript
export function isInt(value: unknown): boolean {
  if (typeof value === "number") {
    return value % 1 === 0;
  } else if (typeof value === "string") {
    const numberValue = parseInt(value, 10);
    return (
      !Number.isNaN(numberValue) &&
      numberValue % 1 === 0 &&
      numberValue.toString() === value  // 防止 "8.5" 被误判为整数
    );
  }
  return false;
}
```

关键细节：`numberValue.toString() === value` 防止了：
- `"8abc"` → `parseInt("8abc")` = 8，但 `"8" !== "8abc"`，返回 false
- `"8.5"` → `parseInt("8.5")` = 8，但 `"8" !== "8.5"`，返回 false（不被误判为整数）

---

### `isFloat` — 浮点数检测

```typescript
export function isFloat(value: unknown): boolean {
  if (typeof value === "number") {
    return value % 1 !== 0;
  } else if (typeof value === "string") {
    const numberValue = parseFloat(value);
    return (
      !Number.isNaN(numberValue) &&
      numberValue % 1 !== 0 &&
      numberValue.toString() === value
    );
  }
  return false;
}
```

检测值是否为浮点数（非整数的数字）。逻辑与 `isInt` 对称，通过 `.toString() === value` 防止误判。

---

### `isString` — 真正的字符串检测

```typescript
export function isString(value: unknown): boolean {
  return (
    typeof value === "string" &&
    (Number.isNaN(parseFloat(value)) || parseFloat(value).toString() !== value)
  );
}
```

**这不是简单的 `typeof === "string"` 检查**，而是检测"**不能被解析为数字的字符串**"：

- `"action"` → `parseFloat("action")` = NaN，是字符串
- `"8.5"` → `parseFloat("8.5").toString()` = `"8.5"` = `"8.5"`，不是（它是数字字符串）

这确保了 `"action"`、`"sci-fi"` 被识别为字符串，而 `"8.5"`、`"100"` 不是（它们应该被 `isFloat` 或 `isInt` 检测）。

---

### `castValue` — 值类型转换（核心函数）

```typescript
export function castValue(input: unknown): string | number | boolean {
  if (isString(input)) {
    return input as string;
  } else if (isInt(input)) {
    return parseInt(input as string, 10);
  } else if (isFloat(input)) {
    return parseFloat(input as string);
  } else if (isBoolean(input)) {
    return Boolean(input);
  } else {
    throw new Error("Unsupported value type");
  }
}
```

**这是整个 utils.ts 的核心函数**，将 LLM 可能返回的各种形式的值转换为正确的 JavaScript 类型。

**转换优先级**（按顺序检查）：
1. 真正的字符串（如 `"action"`）→ `string`
2. 整数形式（如 `8` 或 `"8"`）→ `number`（parseInt）
3. 浮点数形式（如 `8.5` 或 `"8.5"`）→ `number`（parseFloat）
4. 布尔值（如 `true`）→ `boolean`

**关键场景**：LLM 生成的比较条件 `Comparison(gt, rating, "8.5")` 中，value 是字符串 `"8.5"`。通过 `castValue("8.5")` 转换后得到数字 `8.5`，再传给向量数据库的过滤条件，确保数据类型正确。

---

## 设计思路

**为什么不直接用 `JSON.parse`？**

`JSON.parse("8.5")` 可以正确返回 `8.5`，但 `JSON.parse("action")` 会抛出异常。这里的场景更复杂：输入值可能已经是 JS 数字（如 `8.5`），也可能是字符串 `"8.5"`，还可能是完全无法解析的字符串 `"action"`。`castValue` 处理了所有这些情况。

**函数分离的必要性**

将 `isInt`、`isFloat`、`isString` 等检测逻辑拆分为独立函数，而非在 `castValue` 中用 if-else 内联，好处是：可测试性（每个函数可以独立测试）、可复用性（其他地方可以复用这些函数）、可读性（`castValue` 的意图一目了然）。

---

## 与其他文件的关系

| 关系方向 | 文件 | 说明 |
|---|---|---|
| 依赖 | 无（纯工具函数，零内部依赖） | |
| 被使用 | `structured_query/base.ts` | `BasicTranslator.visitComparison` 调用 `castValue`；`mergeFilters` 调用 `isFilterEmpty` |
| 被使用 | `structured_query/functional.ts` | `FunctionalTranslator.visitComparison` 调用 `castValue`；`mergeFilters` 调用 `isFilterEmpty` |

---

## 使用示例

```typescript
import { castValue, isFilterEmpty } from "@langchain/core/structured_query/utils";

// castValue 的实际效果
castValue("8.5");    // → 8.5 (number, isFloat)
castValue("100");    // → 100 (number, isInt)
castValue("action"); // → "action" (string, isString)
castValue(true);     // → true (boolean)
castValue(8.5);      // → 8.5 (number, isFloat 也适用于 number 类型)

// isFilterEmpty 在不同类型过滤器下的行为
isFilterEmpty(undefined);                        // true
isFilterEmpty({});                               // true（空对象）
isFilterEmpty({ rating: { $gt: 8 } });           // false
isFilterEmpty((doc) => doc.metadata.x > 5);     // false（函数过滤器）
isFilterEmpty("rating > 8");                     // false（Milvus 字符串过滤器）
isFilterEmpty("");                               // true（空字符串）
```
