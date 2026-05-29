# retrievers/index.ts 详解

## 概述

`retrievers/index.ts` 是 langchain-core 中检索器体系的核心基础文件。它定义了检索器的输入配置接口、检索器抽象接口，以及最关键的 `BaseRetriever` 抽象类。该文件最重要的设计亮点是：**`BaseRetriever` 通过继承 `Runnable` 类，将检索器无缝融入 LangChain 的 Runnable 链式调用体系**。

---

## 核心类与接口分析

### 1. `BaseRetrieverInput` 接口

```typescript
export interface BaseRetrieverInput {
  callbacks?: Callbacks;
  tags?: string[];
  metadata?: Record<string, unknown>;
  verbose?: boolean;
}
```

用于初始化检索器时传入的配置选项，包含：
- `callbacks`：检索过程中的回调函数数组，用于日志、错误处理、进度追踪等。
- `tags`：标签数组，用于对检索操作进行分类和追踪。
- `metadata`：附加上下文信息的键值对，常用于日志和审计。
- `verbose`：若为 `true`，则启用详细日志输出，默认为 `false`。

---

### 2. `BaseRetrieverInterface` 接口

```typescript
export interface BaseRetrieverInterface<
  Metadata extends Record<string, any> = Record<string, any>,
> extends RunnableInterface<string, DocumentInterface<Metadata>[]> {}
```

通过继承 `RunnableInterface<string, DocumentInterface<Metadata>[]>`，`BaseRetrieverInterface` 明确规定了检索器的**输入类型为 `string`（查询文本）、输出类型为 `DocumentInterface[]`（文档数组）**。这使得检索器在类型层面与整个 Runnable 体系完全兼容。

---

### 3. `BaseRetriever` 抽象类（核心）

```typescript
export abstract class BaseRetriever<
  Metadata extends Record<string, any> = Record<string, any>,
>
  extends Runnable<string, DocumentInterface<Metadata>[]>
  implements BaseRetrieverInterface
```

#### BaseRetriever 如何融入 Runnable 体系

`BaseRetriever` 的设计核心在于它直接继承了 `Runnable<string, DocumentInterface<Metadata>[]>`。这一继承关系带来以下能力：

**1. 可组合性**

检索器可以直接作为 `RunnableSequence` 的一个节点使用，与 LLM、提示模板、输出解析器等无缝组合，例如 RAG（检索增强生成）链：

```typescript
const ragChain = retriever.pipe(formatDocs).pipe(prompt).pipe(llm);
```

**2. 统一调用接口**

所有继承 `Runnable` 的组件都拥有 `.invoke()`、`.stream()`、`.batch()` 等标准方法，检索器因此也具备这些能力，用户无需记忆不同 API。

**3. 回调与追踪集成**

通过 `invoke()` 方法中对 `CallbackManager` 的使用，检索器的每次调用都能自动触发 `handleRetrieverStart`、`handleRetrieverEnd`、`handleRetrieverError` 等生命周期回调，与 LangSmith 等追踪工具深度集成。

---

### `_getRelevantDocuments` 方法

```typescript
_getRelevantDocuments(
  _query: string,
  _callbacks?: CallbackManagerForRetrieverRun
): Promise<DocumentInterface<Metadata>[]>
```

这是子类需要实现的核心方法，包含实际的检索逻辑（如向量数据库查询、关键词搜索等）。注释中指出此方法未来版本将改为 `abstract`，目前为了向后兼容保留了非抽象的形式，但若未实现则抛出错误。

---

### `invoke` 方法（关键实现）

```typescript
async invoke(
  input: string,
  options?: RunnableConfig
): Promise<DocumentInterface<Metadata>[]>
```

`invoke` 是 Runnable 协议的核心方法。`BaseRetriever` 中的实现完成了以下步骤：

1. 通过 `ensureConfig` 和 `parseCallbackConfigArg` 解析并标准化运行时配置。
2. 使用 `CallbackManager.configure()` 合并实例级别和运行时传入的 callbacks、tags、metadata，构建完整的回调管理器。
3. 调用 `callbackManager_.handleRetrieverStart()` 触发检索开始事件。
4. 调用子类实现的 `_getRelevantDocuments()` 执行实际检索。
5. 成功时调用 `handleRetrieverEnd()` 触发结束事件；失败时调用 `handleRetrieverError()` 触发错误事件，并重新抛出异常。

这种设计将**业务逻辑（`_getRelevantDocuments`）与横切关注点（日志、追踪、错误处理）完全分离**，是典型的模板方法模式应用。

---

## 设计思路

**模板方法模式**：`invoke` 作为稳定的模板方法，负责基础设施（回调、日志）；`_getRelevantDocuments` 作为可变的钩子方法，由子类实现具体检索逻辑。

**与 Runnable 的深度整合**：检索器不只是实现了一个接口，而是真正继承了 `Runnable` 的全部能力。这意味着检索器可以直接参与链式调用 (`pipe`)、批量处理 (`batch`)、流式输出 (`stream`)，无需额外适配。

**泛型元数据支持**：通过 `Metadata extends Record<string, any>` 泛型参数，检索器可以与带有任意类型元数据的文档一起使用，提供了良好的类型安全性。

**回调机制的分层合并**：`CallbackManager.configure()` 支持实例级别和请求级别的回调合并，允许全局配置（如日志）和局部配置（如特定请求的追踪）共存。

---

## 与其他文件的关系

| 依赖文件 | 关系说明 |
|---|---|
| `../callbacks/manager.js` | 提供 `CallbackManager`、`Callbacks` 等，用于生命周期事件的触发与管理 |
| `../documents/document.js` | 提供 `DocumentInterface`，检索器的输出类型 |
| `../runnables/base.js` | 提供 `Runnable` 基类和 `RunnableInterface`，检索器的核心基础 |
| `../runnables/config.js` | 提供 `RunnableConfig` 和 `ensureConfig`，用于标准化运行配置 |
| `retrievers/document_compressors/index.ts` | 扩展模块，提供对检索结果进行压缩/过滤的能力 |

---

## 使用示例

```typescript
// 实现自定义检索器
class MyRetriever extends BaseRetriever {
  lc_namespace = ["my_app", "retrievers"];

  async _getRelevantDocuments(query: string): Promise<Document[]> {
    // 自定义检索逻辑
    return mySearchEngine.search(query);
  }
}

// 融入 Runnable 链
const chain = myRetriever.pipe(formatDocs).pipe(llm);
const result = await chain.invoke("什么是 LangChain？");
```
