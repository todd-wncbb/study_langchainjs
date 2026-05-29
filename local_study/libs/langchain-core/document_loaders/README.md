# document_loaders 模块总览

## 模块职责

`document_loaders` 模块定义了 LangChain **文档加载系统的抽象层和官方集成**。文档加载器是 RAG 管道的起点，负责将外部异构数据源（文件、数据库、API、云平台）转换为统一的 `Document` 对象。

该模块分为两层：
- **抽象层**（`base.ts`）：定义最小接口契约，所有加载器必须实现
- **具体实现**（`langsmith.ts`）：LangSmith 平台的官方集成加载器

---

## 模块架构

```
document_loaders/
├── base.ts          # 抽象基类（DocumentLoader 接口 + BaseDocumentLoader 类）
└── langsmith.ts     # LangSmith 数据集加载器
```

### 在整体管道中的位置

```
外部数据源
    │
    ▼
┌──────────────────────────────────────────────┐
│  document_loaders 层                         │
│                                              │
│  DocumentLoader（接口）                      │
│  └── BaseDocumentLoader（抽象基类）          │
│      ├── LangSmithLoader（本模块）            │
│      ├── PDFLoader（@langchain/community）    │
│      ├── CheerioWebBaseLoader（langchain）   │
│      └── ... 数百个社区加载器                │
└──────────────────────────────────────────────┘
    │ load() → Document[]
    ▼
文档处理管道（切分、转换、索引、向量化）
```

---

## 各文件职责对比

| 文件 | 角色 | 继承关系 | 关键方法 |
|------|------|---------|---------|
| `base.ts` | 接口 + 最小基类 | 无继承（顶层抽象） | `load(): Promise<Document[]>` |
| `langsmith.ts` | LangSmith 平台集成 | 继承 `BaseDocumentLoader` | `load()` 通过 LangSmith SDK 拉取数据 |

---

## 继承体系

```
DocumentLoader（接口）
└── BaseDocumentLoader（抽象类，base.ts）
    ├── LangSmithLoader（langsmith.ts） ← 本模块
    └── ... 所有外部加载器（其他包中）
        ├── PDFLoader
        ├── CSVLoader
        ├── CheerioWebBaseLoader
        └── TextLoader
```

---

## 与其他模块的关系

| 方向 | 模块 | 关系说明 |
|------|------|---------|
| 依赖 | `documents/document.ts` | 加载器输出 `Document[]` |
| 被依赖 | `indexing/base.ts` | `index()` 函数接受 `BaseDocumentLoader` 作为文档来源 |
| 外部依赖 | `langsmith` SDK | `LangSmithLoader` 通过 LangSmith Client 拉取数据 |

---

## 设计哲学

1. **最小接口**：`DocumentLoader` 接口只有一个方法 `load()`，降低实现成本，使社区可以轻松创建加载器
2. **数据来源与处理分离**：加载器只负责"加载"，不负责"处理"（切分、过滤由 transformers 负责）
3. **不继承 Runnable**：加载器是数据源，通常不需要接收输入，无需 Runnable 的管道能力
4. **官方集成内置**：LangSmith 加载器内置在 core 包中，体现了 LangSmith 在 LangChain 生态中的核心地位

---

## 文件阅读建议

1. 先读 `base.ts`——极简（21 行），理解最小接口契约
2. 再读 `langsmith.ts`——了解一个完整的加载器如何实现，包括配置设计、异步迭代、内容格式化等实践
3. 参考 `indexing/base.ts` 中 `_isBaseDocumentLoader` 函数，了解加载器如何被索引系统使用
