# documents/transformers.ts 详解

## 概述

`documents/transformers.ts` 定义了**文档转换器（Document Transformer）的抽象基类**。文档转换器是一类将文档数组转换为另一个文档数组的组件，两个数组的长度不必相同。

最典型的应用是**文本切分器（Text Splitter）**：将一个大文档切成多个小文档（chunks），以便向量化存储和检索。其他应用包括：文档去重、格式规范化、内容提取等。

在架构层面，文档转换器继承自 `Runnable`，可以直接嵌入 LCEL（LangChain Expression Language）管道，使文档预处理流水线的构建更加优雅。

---

## 核心类分析

### 1. `BaseDocumentTransformer<RunInput, RunOutput>` 抽象类

```typescript
export abstract class BaseDocumentTransformer<
  RunInput extends DocumentInterface[] = DocumentInterface[],
  RunOutput extends DocumentInterface[] = DocumentInterface[],
> extends Runnable<RunInput, RunOutput> {
  lc_namespace = ["langchain_core", "documents", "transformers"];

  abstract transformDocuments(documents: RunInput): Promise<RunOutput>;

  invoke(input: RunInput, _options?: BaseCallbackConfig): Promise<RunOutput> {
    return this.transformDocuments(input);
  }
}
```

所有文档转换器的抽象基类。通过泛型 `RunInput` 和 `RunOutput` 支持定义具体的输入输出文档类型。

- **`lc_namespace`**：序列化命名空间，用于在 JSON 序列化/反序列化时唯一标识此类。
- **`transformDocuments`**：子类必须实现的核心方法，定义转换逻辑。输入和输出都是文档数组，**两者长度可以不同**（文本切分器输入 1 个大文档，输出 N 个小块）。
- **`invoke`**：将 Runnable 的标准入口直接委托给 `transformDocuments`，有意忽略 `_options` 参数（文档转换通常是纯粹的数据处理操作，不需要回调配置）。

继承 `Runnable` 的好处：转换器可以直接用 `.pipe()` 与其他组件链接：

```typescript
const pipeline = loader.pipe(splitter).pipe(vectorStore.addDocumentsRunnable());
```

---

### 2. `MappingDocumentTransformer` 抽象类

```typescript
export abstract class MappingDocumentTransformer extends BaseDocumentTransformer {
  async transformDocuments(
    documents: DocumentInterface[]
  ): Promise<DocumentInterface[]> {
    const newDocuments = [];
    for (const document of documents) {
      const transformedDocument = await this._transformDocument(document);
      newDocuments.push(transformedDocument);
    }
    return newDocuments;
  }

  abstract _transformDocument(
    document: DocumentInterface
  ): Promise<DocumentInterface>;
}
```

针对"一对一转换"场景的专化基类——每个输入文档对应恰好一个输出文档。

- **`transformDocuments`**：基类已实现好，使用 `for...of` 串行遍历，逐个调用 `_transformDocument`。
- **`_transformDocument`**：子类只需实现此单文档处理方法，无需关心循环逻辑。
- 使用串行遍历（而非 `Promise.all` 并行）确保输出顺序与输入一致，并避免有状态处理时的并发问题。

---

## 两个类的分工

| 特性 | `BaseDocumentTransformer` | `MappingDocumentTransformer` |
|------|--------------------------|------------------------------|
| 输入输出比例 | N → M（任意） | N → N（一对一） |
| 需要实现的方法 | `transformDocuments` | `_transformDocument` |
| 典型用途 | 文本切分器 | 文档内容格式化、元数据添加 |
| 并发处理 | 由实现者决定 | 串行（`for...of`） |

---

## 设计思路

**为什么需要两个抽象类？**

`MappingDocumentTransformer` 是**对常见场景的简化**。一对一转换非常常见（如给每个文档添加时间戳、规范化元数据），如果每次都要在 `transformDocuments` 中写 `for...of` 循环，会造成大量重复代码。`MappingDocumentTransformer` 将循环逻辑固化在基类中，子类只需关注"如何处理单个文档"，符合 DRY 原则。

**为什么继承 Runnable？**

文档转换是数据预处理管道的一部分。在 LangChain 中，整个 RAG 管道（加载 → 切分 → 向量化 → 检索 → 生成）应该是可组合的流水线。将转换器设计为 Runnable，使其可以用 `.pipe()` 无缝连接到管道的其他部分，支持流式处理和批量处理，并与 LangSmith 追踪系统集成。

---

## 与其他文件的关系

| 依赖文件 | 关系说明 |
|---|---|
| `../runnables/base.js` | 提供 `Runnable` 基类，使转换器可以参与 LCEL 管道 |
| `../callbacks/manager.js` | 提供 `BaseCallbackConfig` 类型 |
| `./document.js` | 提供 `DocumentInterface`，定义输入输出类型 |

被 `RecursiveCharacterTextSplitter`、`TokenTextSplitter` 等文本切分器以及各类文档后处理器所继承。

---

## 使用示例

```typescript
// 实现一个简单的文本切分器（继承 BaseDocumentTransformer）
class SimpleSplitter extends BaseDocumentTransformer {
  lc_namespace = ["my_org", "splitters"];

  async transformDocuments(
    documents: DocumentInterface[]
  ): Promise<DocumentInterface[]> {
    const chunks: DocumentInterface[] = [];
    for (const doc of documents) {
      const content = doc.pageContent;
      for (let i = 0; i < content.length; i += 500) {
        chunks.push({
          pageContent: content.slice(i, i + 500),
          metadata: { ...doc.metadata, chunkIndex: Math.floor(i / 500) },
        });
      }
    }
    return chunks;
  }
}

// 实现一个元数据添加器（继承 MappingDocumentTransformer，一对一）
class TimestampAdder extends MappingDocumentTransformer {
  lc_namespace = ["my_org", "transformers"];

  async _transformDocument(document: DocumentInterface): Promise<DocumentInterface> {
    return {
      ...document,
      metadata: { ...document.metadata, processedAt: new Date().toISOString() },
    };
  }
}

// 在 LCEL 管道中使用
const docs = await loader.load();
const processedDocs = await new SimpleSplitter()
  .pipe(new TimestampAdder())
  .invoke(docs);
```
