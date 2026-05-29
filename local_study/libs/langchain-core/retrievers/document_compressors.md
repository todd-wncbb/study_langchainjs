# retrievers/document_compressors/index.ts 详解

## 概述

`retrievers/document_compressors/index.ts` 定义了文档压缩器（Document Compressor）的抽象基类 `BaseDocumentCompressor`。文档压缩器用于对检索器返回的文档列表进行二次处理，通过相关性过滤、内容摘要或提取等手段，减少最终传入 LLM 的上下文量，从而降低 token 消耗并提升回答质量。

在整体架构中，它处于检索流水线的"精炼层"：

```
查询 → 检索器（粗检索） → 文档压缩器（精炼） → 最终相关文档 → LLM
```

典型使用场景是 `ContextualCompressionRetriever`：先用向量数据库粗召回 top-k 文档，再用 LLM 或关键词算法过滤/压缩，只保留真正有用的内容。

---

## 核心类分析

### `BaseDocumentCompressor` 抽象类

```typescript
export abstract class BaseDocumentCompressor {
  abstract compressDocuments(
    documents: DocumentInterface[],
    query: string,
    callbacks?: Callbacks
  ): Promise<DocumentInterface[]>;

  static isBaseDocumentCompressor(x: any): x is BaseDocumentCompressor {
    return x?.compressDocuments !== undefined;
  }
}
```

#### `compressDocuments` 抽象方法

这是所有压缩器必须实现的核心方法：

- **输入**：
  - `documents: DocumentInterface[]`：待压缩的文档数组（通常来自底层检索器的输出）。
  - `query: string`：原始查询字符串，压缩器需要依据查询来判断文档的相关性。
  - `callbacks?: Callbacks`：可选的回调函数，用于日志记录和追踪。
- **输出**：`Promise<DocumentInterface[]>`，压缩后的文档数组。

常见的压缩实现策略包括：
- **LLM 过滤**：使用语言模型判断每个文档是否与查询相关，过滤掉不相关文档。
- **LLM 提取**：使用语言模型从文档中提取与查询最相关的片段，缩短文档内容。
- **嵌入过滤**：通过计算文档与查询的余弦相似度，过滤相似度低于阈值的文档。

`query` 参数的存在是压缩器区别于普通过滤器的关键——压缩是**查询感知的**（query-aware）。

#### `isBaseDocumentCompressor` 静态方法

```typescript
static isBaseDocumentCompressor(x: any): x is BaseDocumentCompressor {
  return x?.compressDocuments !== undefined;
}
```

这是一个**类型保护（Type Guard）**方法，通过鸭子类型检查（检查 `compressDocuments` 方法是否存在）来判断一个对象是否是 `BaseDocumentCompressor` 的实例。这种模式在 LangChain 中很常见，用于在运行时进行类型判断，同时避免 `instanceof` 检查在某些模块系统下可能失效的问题。

---

## 设计思路

**为什么不继承 Runnable？**

`BaseRetriever` 继承了 `Runnable`，而 `BaseDocumentCompressor` 没有。原因在于：

1. **职责不同**：检索器是一个独立的、可组合的 Runnable 节点；而压缩器是检索管道的**内部组件**，通常由 `ContextualCompressionRetriever` 内部调用，不需要暴露为独立的 Runnable。
2. **接口更简洁**：不继承 Runnable 意味着没有 `invoke/stream/batch` 等方法的包袱，接口更清晰。
3. **灵活性**：压缩器可以用各种技术实现（LLM 摘要、关键词过滤、交叉编码器重排序等），保持接口简单允许更多样的实现。

---

## 与其他文件的关系

| 依赖/使用者 | 关系说明 |
|---|---|
| `../../callbacks/manager.js` | 提供 `Callbacks` 类型，用于追踪和日志 |
| `../../documents/document.js` | 提供 `DocumentInterface`，压缩器的输入输出类型 |
| `retrievers/index.ts` | `BaseDocumentCompressor` 被 `ContextualCompressionRetriever` 使用，后者继承自 `BaseRetriever` |

---

## 典型使用模式

```typescript
// 自定义一个简单的关键词过滤压缩器
class KeywordFilter extends BaseDocumentCompressor {
  async compressDocuments(
    documents: DocumentInterface[],
    query: string,
    callbacks?: Callbacks
  ): Promise<DocumentInterface[]> {
    const keywords = query.toLowerCase().split(" ");
    return documents.filter(doc => {
      const content = doc.pageContent.toLowerCase();
      return keywords.some(kw => content.includes(kw));
    });
  }
}

// 与 ContextualCompressionRetriever 配合使用
import { ContextualCompressionRetriever } from "langchain/retrievers/contextual_compression";
const compressionRetriever = new ContextualCompressionRetriever({
  baseCompressor: new KeywordFilter(),
  baseRetriever: vectorStore.asRetriever({ k: 10 }),
});
const docs = await compressionRetriever.invoke("what is RAG?");
```
