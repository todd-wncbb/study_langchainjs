# output_parsers 模块总览

## 模块职责

`output_parsers` 模块负责将 LLM 的原始输出（文本字符串或包含工具调用的消息）转换为结构化的 TypeScript 对象。它是 LangChain 处理 LLM 输出的核心模块，通过统一的 `Runnable` 接口实现可组合性。

## 文件结构与功能

```
output_parsers/
├── base.ts                    # 基础抽象类和异常定义
├── transform.ts               # 流式处理基类
├── string.ts                  # 字符串解析器
├── bytes.ts                   # 字节数组解析器
├── json.ts                    # JSON 解析器（流式）
├── xml.ts                     # XML 解析器（SAX）
├── list.ts                    # 列表解析器（多种格式）
├── structured.ts              # 结构化输出（Zod schema）
├── standard_schema.ts         # 结构化输出（Standard Schema 规范）
├── openai_tools/
│   └── json_output_tools_parsers.ts    # Tool Calling 解析器（新版）
└── openai_functions/
    └── json_output_functions_parsers.ts # Function Calling 解析器（旧版）
```

## 继承层次图

```
Runnable<string|BaseMessage, T>
└── BaseLLMOutputParser<T>          (base.ts)
      ├── BaseOutputParser<T>        (base.ts)
      │   └── BaseTransformOutputParser<T>  (transform.ts)
      │       ├── StringOutputParser          (string.ts)
      │       ├── BytesOutputParser           (bytes.ts)
      │       ├── ListOutputParser            (list.ts)
      │       │   ├── CommaSeparatedListOutputParser
      │       │   ├── CustomListOutputParser
      │       │   ├── NumberedListOutputParser
      │       │   └── MarkdownListOutputParser
      │       └── BaseCumulativeTransformOutputParser<T>  (transform.ts)
      │           ├── JsonOutputParser          (json.ts)
      │           ├── XMLOutputParser           (xml.ts)
      │           ├── JsonOutputFunctionsParser (openai_functions/)
      │           └── JsonOutputToolsParser     (openai_tools/)
      │               └── JsonOutputKeyToolsParser
      ├── StructuredOutputParser<T>            (structured.ts)
      │   ├── JsonMarkdownStructuredOutputParser<T>
      │   └── AsymmetricStructuredOutputParser<T,Y>
      ├── StandardSchemaOutputParser<T>         (standard_schema.ts)
      └── OutputFunctionsParser                 (openai_functions/)
```

## 核心设计模式

### 1. 与 Runnable 的深度集成

所有解析器都是 `Runnable`，可以通过 `pipe` 组合到链中：

```typescript
const chain = prompt.pipe(chatModel).pipe(new JsonOutputParser());
const result = await chain.invoke({ question: "..." });
```

通过继承 `Runnable`，解析器自动获得：
- `invoke`, `stream`, `batch` 方法
- Callbacks/Tracing 支持（`runType: "parser"` 标记）
- 配置传播（`RunnableConfig`）

### 2. 流式处理的两种模式

| 模式 | 基类 | 特点 |
|------|------|------|
| 逐 chunk 解析 | `BaseTransformOutputParser` | 每个 chunk 立即解析输出（字符串、字节） |
| 累积解析 | `BaseCumulativeTransformOutputParser` | chunk 累积后整体解析（JSON、XML） |

### 3. `getFormatInstructions()` 约定

解析器可以提供格式说明字符串，注入到 Prompt 中引导 LLM 生成符合格式的输出：

```typescript
const parser = new StructuredOutputParser(schema);
const formatInstructions = parser.getFormatInstructions();

const prompt = PromptTemplate.fromTemplate(
  "Answer the question.\n{format_instructions}\n\nQuestion: {question}"
);
const formattedPrompt = await prompt.format({
  format_instructions: formatInstructions,
  question: "..."
});
```

### 4. 异常语义

`OutputParserException` 与普通 `Error` 的区别：
- 标识"解析失败"而非"代码错误"
- 携带原始 LLM 输出（用于调试）
- `sendToLLM=true` 时可自动重试（Agent 场景）

## 各解析器选择指南

| 场景 | 推荐解析器 |
|------|----------|
| 只需要文本 | `StringOutputParser` |
| 需要字节流 | `BytesOutputParser` |
| 解析 JSON | `JsonOutputParser` |
| 解析 XML | `XMLOutputParser` |
| 解析列表 | `CommaSeparatedListOutputParser` / `NumberedListOutputParser` |
| 结构化对象（Zod） | `StructuredOutputParser.fromZodSchema(schema)` |
| 结构化对象（跨框架） | `StandardSchemaOutputParser(schema)` |
| Tool Calling 输出 | `JsonOutputToolsParser` / `JsonOutputKeyToolsParser` |
| Function Calling 输出（旧版） | `JsonOutputFunctionsParser` |

## 关键依赖关系

- **上游**：`runnables/` 提供 `Runnable` 基类
- **下游**：`tracers/` 和 `callbacks/` 系统用于监控解析过程
- **平行**：`messages/` 模块提供输入类型（`BaseMessage`, `ContentBlock`）
- **工具**：`utils/json.js`, `utils/json_patch.js`, `utils/sax-js/` 提供底层解析工具
