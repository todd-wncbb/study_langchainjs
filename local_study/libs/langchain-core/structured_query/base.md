# structured_query/base.ts 详解

## 概述

`structured_query/base.ts` 定义了**结构化查询翻译器（Translator）的抽象基类**，以及一个可以直接使用的通用翻译器 `BasicTranslator`。

翻译器的职责是**将 IR（中间表示）翻译为特定向量数据库的原生过滤语法**。`BasicTranslator` 实现了一种通用的翻译逻辑，输出 `{ $and: [...] }`、`{ $or: [...] }` 风格的嵌套对象——这是 MongoDB-style 过滤语法，被 Pinecone、Chroma、Qdrant 等多个数据库使用。

---

## 核心类分析

### 1. `TranslatorOpts` 类型

```typescript
export type TranslatorOpts = {
  allowedOperators: Operator[];
  allowedComparators: Comparator[];
};
```

配置翻译器支持的操作符和比较符白名单。不同数据库支持的操作不同（例如某些数据库不支持 `NE` 比较），通过此配置限制可用范围。

---

### 2. `BaseTranslator<T>` 抽象类

```typescript
export abstract class BaseTranslator<T extends VectorStore = VectorStore>
  extends Visitor<T> {
  abstract formatFunction(func: Operator | Comparator): string;
  abstract mergeFilters(
    defaultFilter: ...,
    generatedFilter: ...,
    mergeType?: "and" | "or" | "replace",
    forceDefaultFilter?: boolean
  ): this["VisitStructuredQueryOutput"]["filter"] | undefined;
}
```

在 `Visitor` 基础上添加了两个额外的抽象方法：
- **`formatFunction`**：将操作符/比较符格式化为目标数据库的函数名字符串（如 `"gt"` → `"$gt"`）
- **`mergeFilters`**：将用户预设过滤器与 LLM 生成的过滤器合并

---

### 3. `BasicTranslator<T>` 类（通用翻译器实现）

```typescript
export class BasicTranslator<T extends VectorStore = VectorStore>
  extends BaseTranslator<T> {
  declare VisitOperationOutput: VisitorOperationResult;
  declare VisitComparisonOutput: VisitorComparisonResult;
  declare VisitStructuredQueryOutput: VisitorStructuredQueryResult;

  allowedOperators: Operator[];  // 默认 [and, or]
  allowedComparators: Comparator[];  // 默认所有 6 种
}
```

提供了完整的 MongoDB-style 翻译实现。

---

## 关键方法详解

### `formatFunction` — 操作符/比较符格式化

```typescript
formatFunction(func: Operator | Comparator): string {
  // 1. 检查是比较符还是操作符
  // 2. 验证是否在允许的白名单中（不在则抛错）
  // 3. 加上 "$" 前缀返回
  return `$${func}`;  // "gt" → "$gt", "and" → "$and"
}
```

这是 MongoDB-style 过滤语法的约定：所有操作符和比较符都加 `$` 前缀。

---

### `visitOperation` — 访问操作节点

```typescript
visitOperation(operation: Operation): this["VisitOperationOutput"] {
  const args = operation.args?.map((arg) => arg.accept(this)) as VisitorResult[];
  return {
    [this.formatFunction(operation.operator)]: args,
  };
}
```

递归处理：对每个子节点调用 `arg.accept(this)` 触发 Visitor 访问，收集结果，组成：`{ "$and": [result1, result2, ...] }`

---

### `visitComparison` — 访问比较节点

```typescript
visitComparison(comparison: Comparison): this["VisitComparisonOutput"] {
  return {
    [comparison.attribute]: {
      [this.formatFunction(comparison.comparator)]: castValue(comparison.value),
    },
  };
}
```

生成格式：`{ "rating": { "$gt": 8.5 } }`。注意 `castValue(comparison.value)` 确保值的类型正确（将字符串形式的数字转换为实际数字）。

---

### `mergeFilters` — 合并两个过滤器（复杂逻辑）

```typescript
mergeFilters(
  defaultFilter: ...,
  generatedFilter: ...,
  mergeType = "and",
  forceDefaultFilter = false
): ...
```

用于将**用户预设的默认过滤器**与 **LLM 根据查询生成的过滤器**合并。

合并模式：
- `"and"`（默认）：两者同时满足。若 LLM 没生成过滤器，则不使用 defaultFilter（除非 `forceDefaultFilter = true`）
- `"or"`：满足其一即可。若 LLM 没生成过滤器，则仅使用 defaultFilter
- `"replace"`：忽略 defaultFilter，只使用 generatedFilter

`forceDefaultFilter` 参数：在 "and" 模式下，即使 LLM 没有生成过滤器也强制使用 defaultFilter（例如：权限控制过滤器，无论 LLM 生成什么都要加上）。

---

## 设计思路

**为什么需要 `BasicTranslator`？**

MongoDB-style 过滤语法（`$and`、`$gt` 等）被许多向量数据库采用。`BasicTranslator` 提供了这种通用实现，让支持此语法的数据库只需继承 `BasicTranslator` 并配置 `allowedOperators`/`allowedComparators`，无需重写翻译逻辑。

**`mergeFilters` 的复杂性必要性**

在自查询检索器中，用户可能预设了某些过滤条件（如"只搜索自己的文档"），同时 LLM 根据查询语义生成了另一些过滤条件。这两者的合并需要灵活处理各种边界情况（一方为空、如何组合等）。

---

## 与其他文件的关系

| 依赖文件 | 关系说明 |
|---|---|
| `../vectorstores.js` | 提供 `VectorStore` 类型约束 |
| `./ir.js` | 所有 IR 类型和 `Visitor` 基类 |
| `./utils.js` | 提供 `isFilterEmpty`（检查过滤器是否为空）、`castValue`（类型转换） |

被 `FunctionalTranslator`（`functional.ts`）和各数据库特定翻译器（`PineconeTranslator`、`ChromaTranslator` 等，在社区包中）所继承，以及被自查询检索器（Self-Query Retriever）使用。

---

## 使用示例

```typescript
import { BasicTranslator } from "@langchain/core/structured_query/base";
import { Operators, Comparators } from "@langchain/core/structured_query/ir";

// 创建针对特定数据库的翻译器（只允许部分操作符）
class ChromaTranslator extends BasicTranslator {
  allowedOperators = [Operators.and, Operators.or];  // 不支持 NOT
  allowedComparators = [
    Comparators.eq, Comparators.ne, Comparators.gt,
    Comparators.gte, Comparators.lt, Comparators.lte,
  ];
}

// 使用 mergeFilters
const translator = new BasicTranslator();
const defaultFilter = { year: { $eq: 2024 } };       // 用户预设
const generatedFilter = { topic: { $eq: "AI" } };     // LLM 生成

// 合并结果：{ $and: [{ year: { $eq: 2024 } }, { topic: { $eq: "AI" } }] }
const merged = translator.mergeFilters(defaultFilter, generatedFilter, "and");
```
