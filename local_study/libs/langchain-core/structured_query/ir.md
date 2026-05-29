# structured_query/ir.ts 详解

## 概述

`structured_query/ir.ts` 定义了**结构化查询的中间表示（IR，Intermediate Representation）**。这是整个结构化查询子系统的核心——它定义了一套抽象语法树（AST）来表示向量数据库元数据过滤条件。

**问题背景**：不同的向量数据库（Pinecone、Weaviate、Chroma、Milvus 等）的过滤条件语法完全不同。LangChain 的解决方案是：让 LLM 生成一个**语言无关的中间表示**（IR），然后通过不同的"翻译器"（Translator）将其转换为各数据库的具体过滤语法。

---

## AST 节点类型体系详解

### 整体 AST 结构

```
StructuredQuery（根节点）
├── query: string（语义搜索文本）
└── filter?: FilterDirective（过滤条件树，可选）
    ├── Comparison（叶节点：单一比较条件）
    │   ├── comparator: Comparator（比较符）
    │   ├── attribute: string（文档元数据字段名）
    │   └── value: ValueTypes（比较值）
    └── Operation（内部节点：逻辑操作）
        ├── operator: Operator（逻辑操作符）
        └── args?: FilterDirective[]（子节点数组，可嵌套）
```

### 操作符类型（Operators）

```typescript
export type AND = "and";  // 逻辑与
export type OR = "or";    // 逻辑或
export type NOT = "not";  // 逻辑非
export type Operator = AND | OR | NOT;

export const Operators: { [key: string]: Operator } = {
  and: "and", or: "or", not: "not",
};
```

`Operators` 常量对象提供了类型安全的引用方式（避免拼写错误）。

### 比较符类型（Comparators）

```typescript
export type EQ = "eq";   // 等于
export type NE = "ne";   // 不等于
export type LT = "lt";   // 小于
export type GT = "gt";   // 大于
export type LTE = "lte"; // 小于等于
export type GTE = "gte"; // 大于等于
export type Comparator = EQ | NE | LT | GT | LTE | GTE;
```

六种比较操作符，覆盖了常见的数值和字符串比较场景。

---

### `Expression` 抽象类（IR 节点基类）

```typescript
export abstract class Expression {
  abstract exprName: "Operation" | "Comparison" | "StructuredQuery";

  accept(visitor: Visitor) {
    if (this.exprName === "Operation") {
      return visitor.visitOperation(this as unknown as Operation);
    } else if (this.exprName === "Comparison") {
      return visitor.visitComparison(this as unknown as Comparison);
    } else if (this.exprName === "StructuredQuery") {
      return visitor.visitStructuredQuery(this as unknown as StructuredQuery);
    }
  }
}
```

**IR 节点的基类**，使用字符串标识符 `exprName` 而非 `instanceof` 进行类型判断（在不同模块版本或 bundle 拆分场景下 `instanceof` 可能失效，字符串比较总是可靠）。

`accept` 方法是访问者模式的"双重分发"实现：
- 第一次分发：运行时通过 `exprName` 判断节点类型
- 第二次分发：调用对应的 `visitor.visit*` 方法（由 Visitor 子类决定如何处理）

---

### `FilterDirective` 抽象类

```typescript
export abstract class FilterDirective extends Expression {}
```

`Expression` 的直接子类，代表"过滤指令"类型的表达式。是 `Comparison` 和 `Operation` 的共同父类，用于类型系统中区分"可以作为过滤条件的表达式"和 `StructuredQuery`（根节点）。

---

### `Comparison` 类（叶节点：单一比较条件）

```typescript
export class Comparison<ValueTypes = string | number> extends FilterDirective {
  exprName = "Comparison" as const;

  constructor(
    public comparator: Comparator,
    public attribute: string,
    public value: ValueTypes
  ) { super(); }
}
```

表示一个简单的比较条件，如：`rating > 8`（`comparator: "gt"`, `attribute: "rating"`, `value: 8`）。泛型 `ValueTypes` 允许值可以是字符串、数字，也可以是自定义类型。

---

### `Operation` 类（内部节点：逻辑操作）

```typescript
export class Operation extends FilterDirective {
  exprName = "Operation" as const;

  constructor(
    public operator: Operator,
    public args?: FilterDirective[]
  ) { super(); }
}
```

表示一个逻辑操作，如：`AND(condition1, condition2)`。`args` 是可选的子节点数组（可以是 `Comparison` 或嵌套的 `Operation`），支持任意深度的嵌套过滤条件树。

---

### `StructuredQuery` 类（根节点）

```typescript
export class StructuredQuery extends Expression {
  exprName = "StructuredQuery" as const;

  constructor(
    public query: string,
    public filter?: FilterDirective
  ) { super(); }
}
```

整个 IR 树的根节点，包含：
- `query`：语义搜索的查询文本（用于向量相似度搜索）
- `filter`：可选的元数据过滤条件树

---

### `Visitor<T>` 抽象类（访问者基类）

```typescript
export abstract class Visitor<T extends VectorStore = VectorStore> {
  declare VisitOperationOutput: object;
  declare VisitComparisonOutput: object;
  declare VisitStructuredQueryOutput: { filter?: T["FilterType"] };

  abstract allowedOperators: Operator[];
  abstract allowedComparators: Comparator[];

  abstract visitOperation(operation: Operation): this["VisitOperationOutput"];
  abstract visitComparison(comparison: Comparison): this["VisitComparisonOutput"];
  abstract visitStructuredQuery(structuredQuery: StructuredQuery): this["VisitStructuredQueryOutput"];
}
```

**访问者模式**的核心：

- **`declare` 字段**：TypeScript 的类型声明技巧——不生成实际的运行时属性，只是声明类型。子类通过 `declare` 覆写这些类型，实现协变类型（covariant type）：
  ```typescript
  // 在 BasicTranslator 中：
  declare VisitOperationOutput: VisitorOperationResult;  // 更具体的类型
  ```
- **`allowedOperators` / `allowedComparators`**：每个翻译器可以限制支持的操作符和比较符范围，不支持的会在运行时抛出错误。
- **三个 `visit*` 方法**：对应三种 IR 节点类型，各自处理不同类型的节点。

---

## Visitor 结果类型

```typescript
// 比较结果：{ "rating": { "$gt": 8 } }
export type VisitorComparisonResult = {
  [attr: string]: { [comparator: string]: string | number | boolean };
};

// 操作结果：{ "$and": [...] }
export type VisitorOperationResult = {
  [operator: string]: VisitorResult[];
};

// 结构化查询结果：{ filter?: ... }
export type VisitorStructuredQueryResult = {
  filter?: VisitorComparisonResult | VisitorOperationResult;
};
```

---

## 完整 IR 树示例

查询"评分高于 8.5 且类型为科幻的电影"：

```
StructuredQuery {
  query: "电影",
  filter: Operation {
    operator: "and",
    args: [
      Comparison { comparator: "gt", attribute: "rating", value: 8.5 },
      Comparison { comparator: "eq", attribute: "genre", value: "sci-fi" }
    ]
  }
}
```

翻译后（BasicTranslator）：`{ $and: [{ rating: { $gt: 8.5 } }, { genre: { $eq: "sci-fi" } }] }`

---

## 设计思路

**为什么使用访问者模式？**

访问者模式允许在**不修改 IR 类本身**的情况下，为 IR 添加新的操作（新的翻译目标）：
- 添加对 Pinecone 的支持：创建新的 `PineconeTranslator extends BaseTranslator`
- 添加对 Weaviate 的支持：创建新的 `WeaviateTranslator extends BaseTranslator`
- IR 类（Comparison、Operation、StructuredQuery）完全不需要修改

这完美遵循了**开闭原则**：对扩展开放（新增 Translator），对修改关闭（不改 IR 类）。

---

## 与其他文件的关系

| 关系方向 | 文件 | 说明 |
|---|---|---|
| 依赖 | `../vectorstores.js` | 提供 `VectorStore` 类型，用于 `Visitor<T>` 的泛型约束 |
| 被使用 | `structured_query/base.ts` | `BaseTranslator` 和 `BasicTranslator` 继承 `Visitor` |
| 被使用 | `structured_query/functional.ts` | `FunctionalTranslator` 继承 `BaseTranslator` |
