# document_loaders/base.ts 详解

## 概述

`document_loaders/base.ts` 定义了 LangChain 文档加载器系统的**最基础抽象**。它的职责极其简单：定义"如何从外部数据源加载文档"的接口契约。

文档加载器是 RAG 管道的**起点**，负责将外部数据（PDF、网页、数据库、API 等）转换为统一的 `Document` 对象数组，供后续处理步骤（文本切分、向量化、索引等）使用。

这个文件是整个加载器体系中最底层的一层，保持了极致的简洁性（整个文件只有 21 行）。

---

## 核心类与接口分析

### 1. `DocumentLoader` 接口

```typescript
export interface DocumentLoader {
  load(): Promise<Document[]>;
}
```

定义文档加载器的**最小接口契约**——只需要一个 `load()` 方法，返回 `Document[]`。

这是整个 LangChain 加载器生态的统一接口。无论是加载 PDF、网页、CSV，还是从数据库、API 拉取数据，所有加载器都实现这一接口。接口的极简性（只有一个方法）体现了**接口隔离原则**：只要求实现者承诺最少的能力。

---

### 2. `BaseDocumentLoader` 抽象类

```typescript
export abstract class BaseDocumentLoader implements DocumentLoader {
  abstract load(): Promise<Document[]>;
}
```

`DocumentLoader` 接口的抽象实现类，所有具体加载器的推荐基类。当前版本的 `BaseDocumentLoader` 非常简洁，只是将接口的 `load()` 声明为 `abstract`（要求子类实现）。这为未来扩展保留了空间（如添加共同方法）。

---

## `load()` 方法的职责

子类实现的核心方法，包含实际的数据加载逻辑：

1. **连接数据源**：打开文件、发起网络请求、查询数据库等
2. **读取内容**：获取原始数据（二进制、文本、JSON 等）
3. **解析转换**：将原始数据转换为 `Document` 对象，填充 `pageContent` 和 `metadata`
4. **返回文档数组**：`Promise<Document[]>`

每个 `Document` 通常对应原始数据的一个逻辑单元：
- PDF 加载器：每页对应一个 Document
- CSV 加载器：每行对应一个 Document
- 网页加载器：整个页面对应一个 Document

---

## 设计思路

**为什么如此简单？**

1. **多样性**：文档来源极其多样（本地文件、网络、数据库、API），不同加载器的内部逻辑差异巨大，不适合在基类中添加过多约束。
2. **避免过度抽象**：只定义最少的接口，允许各种加载器独立演进，不受基类约束。
3. **灵活性优先**：早期 LangChain 版本有 `loadAndSplit()` 等方法，但随着架构演进（Runnable 管道兴起），这些职责更适合由管道组合来实现。

**与 Runnable 的分离**

注意 `BaseDocumentLoader` **没有继承 `Runnable`**（与 `BaseDocumentTransformer` 不同）。这是因为：

- 文档加载器通常是管道的**起点**，不需要接收输入
- 加载器往往是有状态的（持有文件路径、数据库连接等配置），更像是"数据源"而非"变换函数"

如果需要在 LCEL 管道中使用加载器，可以用 `RunnableLambda` 包装：

```typescript
const loaderRunnable = RunnableLambda.from(() => loader.load());
```

---

## 与其他文件的关系

| 关系方向 | 文件 | 说明 |
|---|---|---|
| 依赖 | `../documents/document.js` | 提供 `Document` 类，作为 `load()` 的返回类型 |
| 被继承 | `document_loaders/langsmith.ts` | `LangSmithLoader` 继承此基类 |
| 被使用 | `indexing/base.ts` | `index()` 函数接受加载器作为文档来源，`_isBaseDocumentLoader` 进行类型检测 |

---

## 使用示例

```typescript
import { BaseDocumentLoader } from "@langchain/core/document_loaders/base";
import { Document } from "@langchain/core/documents";

class TextFileLoader extends BaseDocumentLoader {
  constructor(private filePath: string) {
    super();
  }

  async load(): Promise<Document[]> {
    const content = await readFile(this.filePath, "utf-8");
    return [
      new Document({
        pageContent: content,
        metadata: { source: this.filePath, type: "text" },
      }),
    ];
  }
}

// 与 indexing 模块配合
import { index } from "@langchain/core/indexing";
await index({
  docsSource: new TextFileLoader("./data.txt"),  // 传入加载器实例
  recordManager,
  vectorStore,
  options: { cleanup: "full" },
});
```
