# document_loaders/langsmith.ts 详解

## 概述

`document_loaders/langsmith.ts` 实现了 **LangSmith 数据集加载器**。它允许用户将 LangSmith 平台上的数据集（Dataset）中的样例（Examples）加载为 LangChain `Document` 对象，使 LangSmith 数据集可以直接用于 RAG 管道、知识库构建等场景。

LangSmith 是 LangChain 官方提供的 LLM 应用可观测性和评测平台，其数据集功能用于存储测试用例、少样本示例（Few-shot Examples）等结构化数据。此加载器打通了 LangSmith 平台与 LangChain 文档处理管道的桥梁。

---

## 核心类与接口分析

### 1. `LangSmithLoaderFields` 接口（配置参数）

```typescript
export interface LangSmithLoaderFields {
  datasetId?: string;
  datasetName?: string;
  exampleIds?: Array<string>;
  asOf?: Date | string;
  splits?: string[];
  inlineS3Urls?: boolean;
  offset?: number;
  limit?: number;
  metadata?: KVMap;
  filter?: string;
  contentKey?: string;
  formatContent?: (content: any) => string;
  client?: Client;
  clientConfig?: ClientConfig;
}
```

配置参数分为三类：

**数据源定位**（指定加载哪个数据集）：
- `datasetId`：数据集 UUID
- `datasetName`：数据集名称（与 `datasetId` 二选一）
- `exampleIds`：只加载指定 ID 的样例

**数据过滤和分页**：
- `asOf`：加载指定时间点的数据集版本（历史快照）
- `splits`：按数据集分割（如 train/test）过滤
- `offset`/`limit`：分页参数
- `metadata`/`filter`：元数据和表达式过滤

**内容格式化**：
- `contentKey`：支持点号路径（如 `"input.text"`）指定从 inputs 嵌套对象中提取哪个字段作为文档内容
- `formatContent`：自定义内容格式化函数

**客户端配置**（`client` 和 `clientConfig` 二选一）：
- `client`：直接传入已创建的 LangSmith `Client` 实例
- `clientConfig`：传入配置，由加载器内部创建 `Client`

---

### 2. `LangSmithLoader` 类（核心实现）

继承 `BaseDocumentLoader`，实现了从 LangSmith 数据集加载文档的完整逻辑。

#### 构造函数中的关键处理

**互斥验证**：`client` 和 `clientConfig` 不能同时提供：

```typescript
if (fields.client && fields.clientConfig) {
  throw new Error("client and clientConfig cannot both be provided.");
}
this.client = fields.client ?? new Client(fields?.clientConfig);
```

**`contentKey` 点号路径解析**：

```typescript
this.contentKey = fields.contentKey ? fields.contentKey.split(".") : [];
```

将 `"input.text"` 拆分为 `["input", "text"]`，在 `load()` 中递归取值。

---

### `load()` 方法（核心）

```typescript
async load(): Promise<Document[]> {
  const documents: DocumentInterface[] = [];
  for await (const example of this.client.listExamples({ ... })) {
    // 1. 沿 contentKey 路径提取内容
    let content = example.inputs;
    for (const key of this.contentKey) {
      content = content[key];
    }
    const contentStr = this.formatContent(content);

    // 2. 将日期对象转为字符串
    const metadata: KVMap = example;
    ["created_at", "modified_at"].forEach((k) => {
      if (k in metadata && typeof metadata[k] === "object") {
        metadata[k] = metadata[k].toString();
      }
    });

    // 3. 构建 Document
    documents.push({ pageContent: contentStr, metadata });
  }
  return documents;
}
```

**关键设计点**：

1. **异步迭代**：使用 `for await...of` 遍历 `client.listExamples()` 返回的异步迭代器，支持流式处理大型数据集，无需一次性加载所有样例到内存。
2. **整个 Example 作为元数据**：加载的文档不仅包含内容，还带有完整来源信息（id、dataset_id、inputs、outputs 等），非常适合用于评测和调试。
3. **日期序列化**：将 `Date` 对象转为字符串，保证 JSON 序列化友好。

---

### `_stringify` 辅助函数

默认的内容格式化函数：字符串直接返回，对象格式化为带缩进的 JSON 字符串，不可序列化时降级为 `String(x)`。

---

## 与其他文件的关系

| 依赖文件 | 关系说明 |
|---|---|
| `./base.js` | 继承 `BaseDocumentLoader`，实现 `load()` 方法 |
| `../documents/document.js` | 提供 `Document`、`DocumentInterface` 类型 |
| `../utils/async_caller.js` | 提供 `AsyncCallerParams` 类型 |
| `langsmith`（外部依赖） | 提供 `Client`、`KVMap` |

---

## 使用示例

```typescript
import { LangSmithLoader } from "@langchain/core/document_loaders/langsmith";
import { Client } from "langsmith";

// 基础用法
const loader = new LangSmithLoader({
  datasetName: "my-qa-dataset",
  limit: 100,
});
const docs = await loader.load();
console.log(docs[0].pageContent);   // 格式化的 inputs JSON
console.log(docs[0].metadata.id);  // LangSmith 样例 ID

// 提取特定字段作为内容
const loader2 = new LangSmithLoader({
  datasetId: "9a3b36f7-b308-40a5-9b46-6613853b6330",
  contentKey: "question",  // 只取 inputs.question 字段
  limit: 50,
});

// 自定义客户端和格式化
const client = new Client({ apiKey: process.env.LANGSMITH_API_KEY });
const loader3 = new LangSmithLoader({
  client,
  datasetName: "customer-support",
  contentKey: "conversation",
  formatContent: (content) => {
    if (Array.isArray(content)) {
      return content.map(msg => `${msg.role}: ${msg.content}`).join("\n");
    }
    return String(content);
  },
  splits: ["train"],  // 只加载训练集
});

// 历史版本数据集
const loader4 = new LangSmithLoader({
  datasetName: "production-samples",
  asOf: "2024-01-15",  // 加载特定时间点版本
});
```
