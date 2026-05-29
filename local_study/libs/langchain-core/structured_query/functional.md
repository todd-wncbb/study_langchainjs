# structured_query/functional.ts 详解

## 概述

`structured_query/functional.ts` 实现了**函数式翻译器（Functional Translator）**，它是结构化查询系统中一个特殊的翻译器：不将 IR 翻译为特定数据库的 JSON 过滤语法，而是翻译为**原生的 JavaScript 函数过滤器**（`(document: Document) => boolean`）。

这对于不支持原生元数据过滤的向量数据库（或内存向量数据库）非常有用：当数据库的向量检索不支持元数据过滤时，可以先检索所有候选文档，再在应用层用这个函数过滤器进行过滤。

---

## 核心类与类型分析

### `FunctionFilter` 类型

```typescript
export type FunctionFilter = (document: Document) => boolean;
```

一个接受 `Document` 返回布尔值的谓词函数类型。这是 `FunctionalTranslator` 所有输出方法的最终返回类型。

---

### `FunctionalTranslator` 类

```typescript
export class FunctionalTranslator extends BaseTranslator {
  declare VisitOperationOutput: FunctionFilter;
  declare VisitComparisonOutput: FunctionFilter;
  declare VisitStructuredQueryOutput: { filter: FunctionFilter } | { [k: string]: never };

  allowedOperators: Operator[] = [Operators.and, Operators.or];  // 注意：不含 NOT
  allowedComparators: Comparator[] = [/* 全部 6 种 */];
}
```

**输出类型全部是函数**：与 `BasicTranslator` 输出 JSON 对象不同，`FunctionalTranslator` 的所有 `visit*` 方法输出 `FunctionFilter`——接受 `Document` 并返回布尔值的函数。

注意 `allowedOperators` 中**没有 `NOT`**——`NOT` 的函数实现没有被包含在内。

---

## 关键方法详解

### `getAllowedComparatorsForType` — 类型检查

根据比较值的数据类型，返回该类型允许使用的比较符。布尔值只能判断相等或不等（`true > false` 没有语义意义），无法比较大小。

### `getComparatorFunction` — 获取比较函数（高阶函数）

```typescript
getComparatorFunction<C extends Comparator>(
  comparator: Comparator
): (a: string | number, b: ValueType[C]) => boolean {
  switch (comparator) {
    case Comparators.eq: return (a, b) => a === b;
    case Comparators.gt: return (a, b) => a > b;
    // ...
  }
}
```

将比较符字符串映射为实际的比较函数（返回一个二元谓词）。

### `visitOperation` — 生成逻辑操作过滤函数（核心：闭包）

```typescript
visitOperation(operation: Operation): this["VisitOperationOutput"] {
  const { operator, args } = operation;
  const operatorFunction = this.getOperatorFunction(operator);
  return (document: Document) => {
    if (!args) return true;
    return args.reduce((acc, arg) => {
      const result = arg.accept(this);  // 递归翻译子节点为函数
      return operatorFunction(acc, result(document));  // 应用逻辑操作
    }, true);
  };
}
```

**关键设计**：返回一个**闭包**，捕获了 `args`（子节点）和 `operatorFunction`。当这个闭包被调用时（传入实际文档），才进行递归求值。这是**延迟求值（Lazy Evaluation）**的体现：翻译（构建过滤函数）和执行（应用到文档）完全分离。

### `visitComparison` — 生成比较过滤函数

```typescript
visitComparison(comparison: Comparison<string | number | boolean>): ... {
  const { comparator, attribute, value } = comparison;
  const undefinedTrue = [Comparators.ne];
  const comparatorFunction = this.getComparatorFunction(comparator);
  return (document: Document) => {
    const documentValue = document.metadata[attribute];
    if (documentValue === undefined) {
      // ne 操作对于不存在的属性返回 true（缺失值 ≠ 任何指定值）
      if (undefinedTrue.includes(comparator)) return true;
      return false;
    }
    return comparatorFunction(documentValue, castValue(value));
  };
}
```

**处理属性缺失**的策略：`ne`（不等于）对缺失属性返回 `true`（合理），其他比较符返回 `false`。

### `mergeFilters` — 合并函数过滤器

```typescript
mergeFilters(defaultFilter: FunctionFilter, generatedFilter: FunctionFilter, mergeType = "and"): FunctionFilter | undefined {
  if (mergeType === "and") {
    return (document: Document) => defaultFilter(document) && generatedFilter(document);
  } else if (mergeType === "or") {
    return (document: Document) => defaultFilter(document) || generatedFilter(document);
  }
}
```

通过闭包捕获两个函数，返回一个新函数，在被调用时分别调用两个函数并组合结果。

### `formatFunction` — 不实现

```typescript
formatFunction(): string {
  throw new Error("Not implemented");
}
```

`FunctionalTranslator` 不需要格式化函数名（它生成 JS 函数而非字符串），所以此方法直接抛错。这是接口强制要求但无实际意义的方法——`formatFunction` 不应该是 `Visitor` 的接口要求，这是抽象类设计的一个小缺陷。

---

## 设计思路

**组合子（Combinator）模式**

`FunctionalTranslator` 的核心思想是"过滤条件即函数，复合过滤即函数组合"：

```
Comparison(gt, rating, 8)  → (doc) => doc.metadata.rating > 8
Operation(and, [c1, c2])   → (doc) => f1(doc) && f2(doc)
```

小的过滤函数通过高阶函数组合成复杂的过滤逻辑，无需专门的查询语言。

**延迟求值（Lazy Evaluation）**

`visit*` 方法不直接对文档求值，而是返回等待文档输入的闭包，使翻译（构建过滤函数）和执行（应用到文档）可以完全分离。

---

## 与其他文件的关系

| 依赖文件 | 关系说明 |
|---|---|
| `../documents/document.js` | `FunctionFilter` 接受 `Document` 参数 |
| `./ir.js` | IR 类型（`Comparison`、`Operation`、`StructuredQuery`） |
| `./base.js` | 继承 `BaseTranslator` |
| `./utils.js` | `castValue`（类型转换）、`isFilterEmpty` |

主要被内存向量数据库（MemoryVectorStore）等不支持原生元数据过滤的实现使用。

---

## 使用示例

```typescript
import { FunctionalTranslator } from "@langchain/core/structured_query/functional";
import { StructuredQuery, Comparison, Operation, Comparators, Operators } from "@langchain/core/structured_query/ir";
import { Document } from "@langchain/core/documents";

const translator = new FunctionalTranslator();

// 构建 IR
const query = new StructuredQuery(
  "电影",
  new Operation(Operators.and, [
    new Comparison(Comparators.gt, "rating", 8),
    new Comparison(Comparators.eq, "genre", "action"),
  ])
);

// 翻译为函数过滤器
const result = translator.visitStructuredQuery(query);
const filterFn = result.filter!;

// 使用函数过滤文档
const docs = [
  new Document({ pageContent: "...", metadata: { rating: 9.2, genre: "action" } }),
  new Document({ pageContent: "...", metadata: { rating: 7.5, genre: "action" } }),
  new Document({ pageContent: "...", metadata: { rating: 8.8, genre: "comedy" } }),
];

const filtered = docs.filter(filterFn);
// 只有 rating > 8 且 genre === "action" 的文档通过：[第一个文档]
```
