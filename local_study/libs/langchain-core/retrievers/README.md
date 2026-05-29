# retrievers 模块总览

## 模块职责

`retrievers` 模块定义了 LangChain 检索系统的**核心抽象层**。它回答了一个问题："给定一个自然语言查询，如何找到最相关的文档？"

该模块不实现具体的检索逻辑（如向量相似度计算、BM25 关键词匹配），而是定义统一的接口和基类，使所有具体检索器都能以相同的方式被调用、被组合。

---

## 模块架构

```
retrievers/
├── index.ts                      # 检索器基类和接口
└── document_compressors/
    └── index.ts                  # 文档压缩器基类
```

### 检索器两阶段架构

```
用户查询（string）
    │
    ▼
┌─────────────────────────────────────────────────────┐
│  BaseRetriever (retrievers/index.ts)                │
│  ┌──────────────────────────────────────────────┐   │
│  │  invoke()  ──→  _getRelevantDocuments()      │   │
│  │  [生命周期管理]    [子类实现，具体检索逻辑]  │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
    │
    ▼ 粗检索结果（DocumentInterface[]，可能包含噪声）
    │
    ▼（可选）
┌─────────────────────────────────────────────────────┐
│  BaseDocumentCompressor (document_compressors/)     │
│  compressDocuments(docs, query)                     │
│  [根据查询过滤/压缩文档，减少 LLM 上下文]           │
└─────────────────────────────────────────────────────┘
    │
    ▼ 精炼后的文档（DocumentInterface[]）
    │
    ▼
  LLM 生成最终回答
```

---

## 各文件间的关系

### index.ts（检索器基类）

- **角色**：检索器的核心抽象，定义统一接口
- **关键设计**：继承 `Runnable`，融入 LCEL 管道体系
- **子类责任**：实现 `_getRelevantDocuments` 方法
- **典型子类**：VectorStoreRetriever、BM25Retriever、WikipediaRetriever 等

### document_compressors/index.ts（压缩器基类）

- **角色**：检索后处理组件，精炼粗检索结果
- **关键设计**：轻量级纯抽象类，不继承 Runnable
- **子类责任**：实现 `compressDocuments` 方法
- **典型子类**：LLMChainExtractor、EmbeddingsFilter 等

### 协作关系

`BaseRetriever` 和 `BaseDocumentCompressor` 通过 `ContextualCompressionRetriever` 组合：
- `ContextualCompressionRetriever` 持有一个 `BaseRetriever`（负责粗检索）
- 同时持有一个 `BaseDocumentCompressor`（负责精炼）
- 对外仍表现为一个 `BaseRetriever`（透明封装）

---

## 继承体系

```
Serializable (load/serializable.ts)
└── Runnable (runnables/base.ts)
    └── BaseRetriever (retrievers/index.ts)
        ├── VectorStoreRetriever
        ├── BM25Retriever
        ├── ContextualCompressionRetriever
        └── ... 其他具体检索器

BaseDocumentCompressor (retrievers/document_compressors/index.ts)
├── LLMChainExtractor
├── LLMChainFilter
├── EmbeddingsFilter
└── ... 其他具体压缩器
```

---

## 外部依赖

| 依赖模块 | 提供的内容 | 用途 |
|---------|-----------|------|
| `documents/document.ts` | `DocumentInterface` | 检索结果的数据类型 |
| `callbacks/manager.ts` | `CallbackManager`、`Callbacks` | 检索生命周期事件管理 |
| `runnables/base.ts` | `Runnable`、`RunnableInterface` | LCEL 管道集成 |
| `runnables/config.ts` | `RunnableConfig`、`ensureConfig` | 运行时配置管理 |

---

## 文件阅读建议

1. 先读 `documents/document.ts`——理解 `DocumentInterface` 的结构，因为它是检索器输出的数据类型
2. 再读 `retrievers/index.ts`——理解检索器的生命周期（invoke → _getRelevantDocuments）和 Runnable 集成
3. 最后读 `document_compressors/index.ts`——理解压缩器如何作为检索器的后处理组件

---

## 设计哲学

1. **关注点分离**：检索器（"检索什么"）与压缩器（"如何精炼"）职责分离，互不耦合
2. **开闭原则**：基类对扩展开放（随意新增检索器）、对修改关闭（不需要改动基类）
3. **管道可组合**：通过继承 `Runnable`，检索器是可组合的管道节点，而非孤立的工具函数
4. **一致的生命周期**：所有检索器通过 `invoke` 方法触发统一的开始/结束/错误回调，使监控和追踪无需侵入业务代码
