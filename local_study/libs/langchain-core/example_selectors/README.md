# example_selectors 模块总览

## 模块职责

`example_selectors` 模块为 LangChain 的**少样本提示（Few-shot Prompting）**提供了动态示例选择能力。与静态地将固定示例硬编码到提示词不同，示例选择器根据当前输入动态地从示例池中挑选最合适的示例，使提示词更贴合当前任务。

此外，该模块还包含一个**提示模板选择器**（`conditional.ts`），根据语言模型类型选择适合该模型的提示格式。

---

## 模块架构

```
example_selectors/
├── base.ts                # 示例选择器抽象基类（BaseExampleSelector）
├── conditional.ts         # 提示模板选择器（ConditionalPromptSelector）
├── length_based.ts        # 基于长度的示例选择器
└── semantic_similarity.ts # 基于语义相似度的示例选择器
```

### 示例选择器在提示系统中的位置

```
示例池（Example Pool）
    │
    ▼
┌──────────────────────────────────────────────────┐
│  example_selectors 层                            │
│                                                  │
│  BaseExampleSelector（抽象基类）                 │
│  ├── LengthBasedExampleSelector                  │
│  │   按长度限制贪心选择                          │
│  └── SemanticSimilarityExampleSelector           │
│      用向量相似度找最相关示例                    │
└──────────────────────────────────────────────────┘
    │ selectExamples(inputVariables) → Example[]
    ▼
FewShotPromptTemplate（prompts 模块）
    │ 将选出的示例嵌入提示词
    ▼
LLM
```

---

## 各文件职责对比

| 文件 | 主要类 | 选择依据 | 继承关系 |
|------|--------|---------|---------|
| `base.ts` | `BaseExampleSelector` | 抽象基类 | 继承 `Serializable` |
| `length_based.ts` | `LengthBasedExampleSelector` | 文本长度（token 数近似）| 继承 `BaseExampleSelector` |
| `semantic_similarity.ts` | `SemanticSimilarityExampleSelector` | 向量语义相似度 | 继承 `BaseExampleSelector` |
| `conditional.ts` | `ConditionalPromptSelector` | 模型类型条件判断 | 继承 `BasePromptSelector`（独立体系） |

---

## 继承体系

```
Serializable (load/serializable.ts)
└── BaseExampleSelector (base.ts)
    ├── LengthBasedExampleSelector (length_based.ts)
    └── SemanticSimilarityExampleSelector (semantic_similarity.ts)

BasePromptSelector (conditional.ts)  [独立体系，不继承 BaseExampleSelector]
└── ConditionalPromptSelector (conditional.ts)
```

---

## 各选择策略比较

| 策略 | 时间复杂度 | 需要嵌入模型 | 适用场景 |
|------|-----------|------------|---------|
| `LengthBasedExampleSelector` | O(n)——线性扫描 | 否 | Token 预算有限；示例无语义差异 |
| `SemanticSimilarityExampleSelector` | O(1) 查询（向量数据库） | 是 | 需要找语义最相关的示例；示例池较大 |
| 固定示例（无选择器） | O(1) | 否 | 示例池小；所有情况适用相同示例 |

---

## 外部依赖

| 依赖模块 | 用途 |
|---------|------|
| `load/serializable.ts` | `BaseExampleSelector` 继承 `Serializable`，支持序列化 |
| `prompts/base.ts` | 提供 `Example` 类型（`Record<string, string>`） |
| `prompts/prompt.ts` | `LengthBasedExampleSelector` 使用 `PromptTemplate` 格式化示例 |
| `vectorstores.ts` | `SemanticSimilarityExampleSelector` 使用向量数据库 |
| `documents/document.ts` | `SemanticSimilarityExampleSelector` 将示例存为 `Document` |
| `language_models/base.ts` | `ConditionalPromptSelector` 接收 `BaseLanguageModelInterface` |

---

## 关键设计模式

1. **策略模式**：不同的示例选择算法封装为独立类，通过 `BaseExampleSelector` 接口统一调用
2. **工厂方法**：`LengthBasedExampleSelector.fromExamples()` 和 `SemanticSimilarityExampleSelector.fromExamples()` 提供便捷的批量初始化
3. **预计算缓存**：`LengthBasedExampleSelector` 在 `addExample` 时预计算长度，避免 `selectExamples` 时重复计算
4. **示例即文档**：`SemanticSimilarityExampleSelector` 将示例存为 `Document` 对象（pageContent 用于向量化，metadata 存原始示例），复用了整个向量数据库基础设施

---

## 文件阅读建议

1. 先读 `base.ts`——极短（23 行），理解 `addExample` + `selectExamples` 两个核心方法
2. 再读 `length_based.ts`——理解贪心长度选择算法和预计算缓存设计
3. 读 `semantic_similarity.ts`——理解"示例即文档"的设计模式和向量搜索的使用
4. 最后读 `conditional.ts`——理解提示模板选择器（注意：这是**提示**选择器，不是**示例**选择器）
