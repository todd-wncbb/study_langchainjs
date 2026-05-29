# structured_query 模块总览

## 模块职责

`structured_query` 模块实现了 LangChain 的**自查询检索（Self-Query Retrieval）系统**的核心基础设施。

**核心思想**：让 LLM 理解自然语言查询，自动将其分解为：
1. **语义搜索查询**（向量相似度检索部分）
2. **元数据过滤条件**（精确匹配部分）

例如，"评分高于 8.5 分的科幻电影"被分解为：
- 语义查询：`"电影"`（向量检索）
- 元数据过滤：`rating > 8.5 AND genre = "sci-fi"`

---

## 模块架构

```
structured_query/
├── ir.ts           # 中间表示（AST 节点类）
├── base.ts         # 翻译器抽象基类 + BasicTranslator（MongoDB 风格）
├── functional.ts   # 函数式翻译器（JS 函数过滤）
└── utils.ts        # 工具函数（类型判断和值转换）
```

### 完整数据流

```
自然语言查询（用户输入）
    │
    ▼ LLM + 提示词工程（Self-Query Retriever 中）
┌─────────────────────────────────────────────────────┐
│  structured_query/ir.ts                             │
│                                                     │
│  StructuredQuery {                                  │
│    query: "科幻电影",                               │
│    filter: Operation(and, [                         │
│      Comparison(gt, "rating", "8.5"),   ← LLM 生成 │
│      Comparison(eq, "genre", "sci-fi")  ← LLM 生成 │
│    ])                                               │
│  }                                                  │
└─────────────────────────────────────────────────────┘
    │
    ▼ Translator.visitStructuredQuery(ir)
    │
    ├──→ BasicTranslator（base.ts）
    │    { $and: [{ rating: { $gt: 8.5 } }, { genre: { $eq: "sci-fi" } }] }
    │    → 传给 Pinecone / Chroma / Qdrant 等数据库
    │
    └──→ FunctionalTranslator（functional.ts）
         (doc) => doc.metadata.rating > 8.5 && doc.metadata.genre === "sci-fi"
         → 在应用层过滤文档（内存数据库等）
```

---

## 各文件职责对比

| 文件 | 角色 | 核心抽象 | 输出类型 |
|------|------|---------|---------|
| `ir.ts` | IR 定义层 | `Expression`、`Comparison`、`Operation`、`StructuredQuery`、`Visitor` | AST 节点类 |
| `base.ts` | 翻译器基础层 | `BaseTranslator`、`BasicTranslator` | JSON 对象（MongoDB 风格） |
| `functional.ts` | 函数式翻译层 | `FunctionalTranslator` | JS 函数（`(doc) => boolean`） |
| `utils.ts` | 工具支持层 | `castValue`、`isFilterEmpty` | 工具函数 |

---

## 继承体系

```
VectorStore（vectorstores.ts）
    ↑ 泛型约束
Visitor<T> (ir.ts)                  [访问者模式基类]
└── BaseTranslator<T> (base.ts)     [翻译器抽象基类，增加 formatFunction + mergeFilters]
    ├── BasicTranslator<T> (base.ts)         [MongoDB 风格翻译，输出 JSON 对象]
    │   └── PineconeTranslator               [数据库特定翻译器（社区包）]
    │   └── ChromaTranslator                 [数据库特定翻译器（社区包）]
    └── FunctionalTranslator (functional.ts) [函数式翻译，输出 JS 函数]

Expression (ir.ts)                  [IR 节点基类]
└── FilterDirective (ir.ts)
    ├── Comparison (ir.ts)          [叶节点：单一比较条件]
    └── Operation (ir.ts)           [内部节点：逻辑操作（and/or/not）]
└── StructuredQuery (ir.ts)         [根节点：查询 + 过滤条件]
```

---

## 设计模式

### 访问者模式（Visitor Pattern）

这是整个模块的核心设计模式：

- **元素类**（`Expression` 子类）：持有数据（比较符、操作符、属性值），提供 `accept(visitor)` 方法
- **访问者类**（`Visitor` 子类）：持有逻辑，通过 `visit*` 方法处理不同类型的节点
- **双重分发**：`node.accept(visitor)` 先分发到具体节点类型，再分发到访问者的对应处理方法

**优势**：添加新的翻译目标（新数据库）只需新建一个 `Visitor` 子类，无需修改 IR 类。

### 中间表示（IR）的意义

IR 是"语言无关"的——它不是任何数据库的查询语言，而是一个通用的抽象语法树。这使得：
1. LLM 只需学会生成一种 IR 格式
2. 新数据库支持只需编写一个翻译器
3. 翻译器可以独立测试（不依赖实际数据库）

---

## 文件间依赖关系

```
utils.ts ←── base.ts ←── functional.ts
    ↑              ↑
ir.ts ──────────────┘
```

- `ir.ts` 是依赖最少的（只依赖 `vectorstores.ts`）
- `utils.ts` 完全独立（无内部依赖）
- `base.ts` 依赖 `ir.ts` 和 `utils.ts`
- `functional.ts` 依赖 `ir.ts`、`base.ts` 和 `utils.ts`

---

## 外部依赖

| 依赖模块 | 用途 |
|---------|------|
| `vectorstores.ts` | `VectorStore` 类型，用于 `Visitor<T>` 的泛型约束和 `FilterType` |
| `documents/document.ts` | `Document`，`FunctionFilter` 接受的参数类型 |

---

## 文件阅读建议

1. 先读 `utils.ts`——最简单（无依赖），理解 `castValue` 和 `isFilterEmpty` 的语义
2. 再读 `ir.ts`——理解 IR 的 AST 结构（`Comparison`、`Operation`、`StructuredQuery`）和 `Visitor` 接口，以及 `accept` 方法的双重分发机制，重点关注 AST 节点类型体系
3. 读 `base.ts`——理解 `BasicTranslator` 如何将 IR 翻译为 MongoDB 风格 JSON，以及 `mergeFilters` 的逻辑
4. 最后读 `functional.ts`——理解函数式翻译的实现，对比 `BasicTranslator` 的差异（输出函数 vs 输出 JSON）
