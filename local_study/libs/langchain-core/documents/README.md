# documents 模块总览

## 模块职责

`documents` 模块定义了 LangChain 中**文档数据的核心抽象**。它回答两个问题：

1. "文档长什么样？"——`document.ts` 定义了文档的数据结构
2. "文档如何被转换？"——`transformers.ts` 定义了文档转换的抽象接口

这是 LangChain 中**被引用最广泛的模块之一**，几乎所有涉及文档处理的组件（加载器、检索器、向量数据库、索引系统）都依赖于此模块定义的类型。

---

## 模块架构

```
documents/
├── document.ts       # 文档数据结构（Document 类）
└── transformers.ts   # 文档转换器抽象（BaseDocumentTransformer）
```

### 数据流向

```
外部数据源（PDF/网页/数据库）
    │
    ▼ document_loaders/
┌─────────────────────────────┐
│  Document[]                 │  ← document.ts 定义的数据结构
│  { pageContent, metadata,   │
│    id? }                    │
└─────────────────────────────┘
    │
    ▼ documents/transformers.ts（文本切分、格式化等）
┌─────────────────────────────┐
│  Document[]（转换后）       │
│  （可能是切分的小块）        │
└─────────────────────────────┘
    │
    ├─→ vectorstores（向量化存储）
    ├─→ retrievers（检索返回）
    └─→ indexing（索引管理）
```

---

## 各文件职责

### document.ts（数据结构）

- **角色**：整个文档系统的**基石**，定义文档的数据格式
- **核心类**：`Document`、`DocumentInterface`、`DocumentInput`
- **依赖**：零内部依赖（依赖图的叶节点）
- **三个类型的关系**：
  - `DocumentInput`：构造参数（`metadata` 可选）
  - `DocumentInterface`：运行时接口（`metadata` 必填）
  - `Document`：具体实现类（同时实现两个接口）

### transformers.ts（转换抽象）

- **角色**：文档预处理管道的**抽象层**
- **核心类**：`BaseDocumentTransformer`（N→M）、`MappingDocumentTransformer`（N→N）
- **依赖**：`document.ts`（输入输出类型）、`runnables/base.ts`（Runnable 能力）
- **被依赖者**：文本切分器、文档后处理器

---

## 继承体系

```
Document (document.ts)
implements DocumentInput, DocumentInterface

Runnable (runnables/base.ts)
└── BaseDocumentTransformer (transformers.ts)  [输入N文档 → 输出M文档]
    ├── RecursiveCharacterTextSplitter
    ├── TokenTextSplitter
    └── MappingDocumentTransformer (transformers.ts)  [输入N文档 → 输出N文档]
        └── ... 一对一转换器
```

---

## 关键设计决策

| 决策 | 说明 |
|------|------|
| `Document` 不继承 `Serializable` | 保持极简，避免引入序列化依赖，文档本身就是简单的数据对象 |
| `metadata` 使用泛型 | 允许强类型元数据，同时保持默认 `Record<string, any>` 的灵活性 |
| `id` 为可选字段 | 兼容现有实现，未来版本可能改为必填 |
| `BaseDocumentTransformer` 继承 `Runnable` | 文档转换器可以参与 LCEL 管道，支持链式组合 |
| `MappingDocumentTransformer` 使用串行遍历 | 保证输出顺序，避免状态竞争 |

---

## 文件阅读建议

1. 先读 `document.ts`——理解 `Document`、`DocumentInterface`、`DocumentInput` 三者的区别（构造参数 vs 运行时接口 vs 具体类）
2. 再读 `transformers.ts`——理解 `BaseDocumentTransformer` vs `MappingDocumentTransformer` 的适用场景（N→M vs N→N）
3. 结合 `document_loaders/base.ts` 和 `retrievers/index.ts` 理解文档在完整管道中的流动
