# documents/document.ts 详解

## 概述

`documents/document.ts` 是 langchain-core 中**最基础、最核心的文件之一**。它定义了 `Document` 类，这是贯穿整个 LangChain 生态系统的**统一文档数据结构**。

无论是文档加载器（Document Loader）加载的 PDF、网页，还是检索器从向量数据库取回的结果，或是文本切分器产生的文本块，所有"文档"在 LangChain 中都以 `Document` 类的形式流转。它是整个 RAG（检索增强生成）管道的**基本数据单元**。

---

## 核心类与接口分析

### 1. `DocumentInput<Metadata>` 接口（构造参数类型）

```typescript
export interface DocumentInput<
  Metadata extends Record<string, any> = Record<string, any>,
> {
  pageContent: string;
  metadata?: Metadata;
  id?: string;
}
```

作为 `Document` 类构造函数的参数类型。`metadata` 是可选的（`?`），因为在创建文档时可能尚未确定元数据。

---

### 2. `DocumentInterface<Metadata>` 接口（标准契约）

```typescript
export interface DocumentInterface<
  Metadata extends Record<string, any> = Record<string, any>,
> {
  pageContent: string;
  metadata: Metadata;
  id?: string;
}
```

定义"文档对象"的接口形状，是整个系统中类型检查的标准。与 `DocumentInput` 的区别在于 `metadata` 是**必填的**（无 `?`），因为经过初始化的文档必须有元数据（即使是空对象 `{}`）。

整个 LangChain 代码库中凡是处理文档的地方，类型签名几乎都使用 `DocumentInterface` 而非具体的 `Document` 类，这遵循了"依赖接口而非实现"的原则。

---

### 3. `Document<Metadata>` 类（核心实现）

```typescript
export class Document<
  Metadata extends Record<string, any> = Record<string, any>,
>
  implements DocumentInput, DocumentInterface
{
  pageContent: string;
  metadata: Metadata;
  id?: string;

  constructor(fields: DocumentInput<Metadata>) {
    this.pageContent =
      fields.pageContent !== undefined ? fields.pageContent.toString() : "";
    this.metadata = fields.metadata ?? ({} as Metadata);
    this.id = fields.id;
  }
}
```

`DocumentInterface` 的具体实现类，是实际在系统中传递的文档对象。

---

## 关键属性详解

### `pageContent: string`

文档的**主要文本内容**。在构造时进行了防御性处理：调用 `.toString()` 将传入值强制转为字符串，未定义时默认为空字符串。

### `metadata: Metadata`

**附加结构化信息**，默认为空对象 `{}`。元数据不参与语义检索，但用于：
- **来源追踪**：`{ source: "https://example.com/doc.pdf", page: 3 }`
- **时间戳**：`{ created_at: "2024-01-15" }`
- **过滤条件**：在结构化查询（Structured Query）中用于元数据过滤
- **上下文信息**：`{ author: "John", chapter: "Introduction" }`

泛型参数 `Metadata` 允许精确定义元数据结构：

```typescript
interface ArticleMetadata {
  source: string;
  author: string;
}

const doc = new Document<ArticleMetadata>({
  pageContent: "...",
  metadata: { source: "news.com", author: "Jane" }
});
// doc.metadata.author 的类型是 string（而不是 any）
```

### `id?: string`

**可选的文档唯一标识符**，建议格式化为 UUID，但不强制。当前为可选字段，未来版本可能改为必填（注释中有明确说明）。在向量数据库操作中，`id` 用于精确定位文档（更新、删除）。

---

## 设计思路

**为什么 Document 如此简单？**

`Document` 类故意保持极简——只有三个字段，构造函数做最少的初始化工作：

1. **单一职责**：`Document` 只是数据容器，不包含任何处理逻辑（加载、切分、压缩等都在其他类中）。
2. **序列化友好**：简单的纯数据对象易于 JSON 序列化/反序列化，便于在网络传输、缓存存储中使用。
3. **接口与实现分离**：通过 `DocumentInterface` 接口，系统的各个部分可以依赖接口而非具体类，允许不同的实现（如 `_HashedDocument`）在需要时替换。

**泛型元数据的平衡**

使用 `Metadata extends Record<string, any>` 而非 `Record<string, unknown>` 是一个有意的选择：使用 `any` 降低了类型约束，使得元数据访问更方便（无需频繁类型断言），代价是牺牲了部分类型安全性。这是 LangChain 面向广泛用户群体的实用主义权衡。

---

## 与其他文件的关系

`Document` 和 `DocumentInterface` 是整个 langchain-core 中被引用最多的类型，且 `document.ts` 本身**不依赖任何项目内部文件**，是依赖图中的**叶节点**：

| 使用方 | 用途 |
|---|---|
| `retrievers/index.ts` | 检索器的返回类型是 `DocumentInterface<Metadata>[]` |
| `document_loaders/base.ts` | 加载器返回 `Document[]` |
| `documents/transformers.ts` | 转换器处理 `DocumentInterface[]` |
| `indexing/base.ts` | 索引函数处理 `DocumentInterface[]` |
| `vectorstores.ts` | 向量数据库存储和检索 `Document` |

---

## 使用示例

```typescript
import { Document } from "@langchain/core/documents";

// 基础用法
const doc = new Document({
  pageContent: "LangChain is a framework for developing LLM applications.",
  metadata: {
    source: "https://docs.langchain.com",
    page: 1,
  },
  id: "550e8400-e29b-41d4-a716-446655440000",
});

// 使用泛型确保元数据类型安全
interface WebPageMetadata {
  url: string;
  title: string;
  scrapedAt: string;
}

const typedDoc = new Document<WebPageMetadata>({
  pageContent: "Welcome to LangChain!",
  metadata: {
    url: "https://langchain.com",
    title: "LangChain Home",
    scrapedAt: new Date().toISOString(),
  },
});
// TypeScript 知道 typedDoc.metadata.url 是 string
```
