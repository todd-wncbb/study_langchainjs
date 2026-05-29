# tools/utils.ts 代码解释

## 概述

`utils.ts` 是 tools 模块的工具函数文件，提供三个辅助函数用于工具调用的类型检查和异常处理。虽然文件很短，但这些函数在 `index.ts` 的核心工具调用流程中被频繁使用。

## 函数分析

### `_isToolCall(toolCall?: unknown): toolCall is ToolCall`

```typescript
export function _isToolCall(toolCall?: unknown): toolCall is ToolCall {
  return !!(
    toolCall &&
    typeof toolCall === "object" &&
    "type" in toolCall &&
    toolCall.type === "tool_call"
  );
}
```

**功能**：TypeScript 类型守卫，检查一个未知值是否是 `ToolCall` 对象。

**检查条件**：
1. 值存在（非 `null`/`undefined`）
2. 是对象类型
3. 有 `type` 属性
4. `type` 值为 `"tool_call"`

**使用场景**：在 `StructuredTool.invoke` 中区分工具调用输入的来源：

```typescript
if (_isToolCall(input)) {
  toolInput = input.args;  // 从 ToolCall 提取 args
  enrichedConfig = { ...enrichedConfig, toolCall: input };
} else {
  toolInput = input;  // 直接使用输入
}
```

---

### `_configHasToolCallId(config?: unknown): config is { toolCall: { id?: string } }`

```typescript
export function _configHasToolCallId(
  config?: unknown
): config is { toolCall: { id?: string } } {
  return !!(
    config &&
    typeof config === "object" &&
    "toolCall" in config &&
    config.toolCall != null &&
    typeof config.toolCall === "object" &&
    "id" in config.toolCall &&
    typeof config.toolCall.id === "string"
  );
}
```

**功能**：类型守卫，检查配置对象是否包含有效的工具调用 ID。

**使用场景**：当工具输入不是 `ToolCall` 对象时，通过配置中的 `toolCall.id` 来确定工具调用 ID：

```typescript
if (!toolCallId && _configHasToolCallId(config)) {
  toolCallId = config.toolCall.id;
}
```

这支持了一种场景：工具输入是普通对象（如 `{ query: "..." }`），但配置中携带了关联的工具调用 ID，用于生成正确的 `ToolMessage` 响应。

---

### `ToolInputParsingException` 异常类

```typescript
export class ToolInputParsingException extends Error {
  output?: string;

  constructor(message: string, output?: string) {
    super(message);
    this.output = output;
  }
}
```

**功能**：工具输入解析失败时抛出的专用异常，与一般错误区分开来。

**`output` 属性**：存储导致解析失败的原始输入（JSON 字符串形式），便于调试和日志记录。

**使用场景**：在 `StructuredTool.call` 中，当 Zod 或 JSON Schema 验证失败时抛出：

```typescript
// Zod 验证失败
throw new ToolInputParsingException(
  `Received tool input did not match expected schema\nDetails: ...`,
  JSON.stringify(arg)
);

// JSON Schema 验证失败
throw new ToolInputParsingException(
  `Received tool input did not match expected schema\nDetails: ...`,
  JSON.stringify(arg)
);
```

## 与 `OutputParserException` 的对比

| 特性 | `ToolInputParsingException` | `OutputParserException` |
|------|---------------------------|------------------------|
| 位置 | `tools/utils.ts` | `output_parsers/base.ts` |
| 触发时机 | 工具**输入**验证失败 | LLM **输出**解析失败 |
| 重试机制 | 无（工具层） | 有 `sendToLLM` 选项 |
| 携带信息 | `output`（原始输入） | `llmOutput`、`observation` |

## 设计思路

将这些工具函数单独提取到 `utils.ts` 的原因：
1. `index.ts` 已经很大（1000+ 行），分离关注点
2. 这些函数可以被测试文件独立测试
3. `ToolInputParsingException` 在某些场景中需要单独导入（而不需要导入整个 tools 模块）

## 与其他文件的关系

- **被导入**：`index.ts` 导入并使用所有三个导出
- **依赖**：`../messages/tool.js` 中的 `ToolCall` 类型
- **被重新导出**：`index.ts` 将 `ToolInputParsingException` 重新导出
