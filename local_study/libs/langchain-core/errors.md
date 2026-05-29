# errors/index.ts — LangChain 错误体系

## 概述

`errors/index.ts` 定义了 LangChain 框架的完整错误类型体系。基于 `utils/namespace.ts` 的命名空间品牌机制（Symbol-based branding），构建了一套可跨包版本安全识别的错误类层次结构。

---

## `LangChainErrorCodes` 类型

```typescript
export type LangChainErrorCodes =
  | "CONTEXT_OVERFLOW"
  | "INVALID_PROMPT_INPUT"
  | "INVALID_TOOL_RESULTS"
  | "MESSAGE_COERCION_FAILURE"
  | "MODEL_AUTHENTICATION"
  | "MODEL_NOT_FOUND"
  | "MODEL_RATE_LIMIT"
  | "OUTPUT_PARSING_FAILURE"
  | "MODEL_ABORTED";
```

标准错误代码枚举，用于机器可读的错误分类。每个错误代码对应 LangChain 文档的专属排查页面（URL 格式：`https://docs.langchain.com/oss/javascript/langchain/errors/${lc_error_code}/`）。

---

## `addLangChainErrorFields()` 函数（已废弃）

```typescript
/** @deprecated 应改为继承 LangChainError */
export function addLangChainErrorFields(
  error: any,
  lc_error_code: LangChainErrorCodes
) {
  (error as any).lc_error_code = lc_error_code;
  error.message = `${error.message}\n\nTroubleshooting URL: https://docs.langchain.com/.../${lc_error_code}/\n`;
  return error;
}
```

旧版 API，通过给任意错误对象动态附加 `lc_error_code` 字段和排查链接来标记 LangChain 错误。现已废弃，应改为继承 `LangChainError` 子类。

---

## 错误命名空间

```typescript
export const ns = baseNs.sub("error");
```

通过 `utils/namespace.ts` 中的 `baseNs.sub("error")` 创建错误专用命名空间。此命名空间用于所有 LangChain 错误类的品牌标记（brand），使 `isInstance` 方法能跨包版本识别错误。

详见 `utils/namespace.md` 了解命名空间机制。

---

## `LangChainError` 基类

```typescript
export class LangChainError extends ns.brand(Error) {
  readonly name: string = "LangChainError";

  constructor(message?: string) {
    super(message);
    if (Error.captureStackTrace) {
      Error.captureStackTrace(this, this.constructor);
    }
  }
}
```

### 关键设计

**`ns.brand(Error)` 的作用**：

`ns.brand(Error)` 返回一个新的类，该类：
1. 继承 `Error` 的所有行为
2. 在实例上附加了命名空间 Symbol 标记
3. 提供 `LangChainError.isInstance(obj)` 静态方法，通过 Symbol 检查而非 `instanceof`

这解决了多包版本共存问题：当 `@langchain/core` 同时存在 v0.2 和 v0.3 两个版本时，`instanceof LangChainError` 可能返回 `false`（不同的类引用），但 `LangChainError.isInstance(err)` 仍能正确识别（因为使用的是 `Symbol.for()` 全局共享的 Symbol）。

**`Error.captureStackTrace`**：

V8 引擎（Node.js/Chrome）特有的 API，从栈帧中排除 `LangChainError` 构造函数本身，使错误栈直接指向实际出错的代码位置。

### 使用方式

```typescript
try {
  await model.invoke("hello");
} catch (error) {
  if (LangChainError.isInstance(error)) {
    console.log("Got a LangChain error:", error.message);
  }
}
```

---

## `ModelAbortError` 类

```typescript
export class ModelAbortError extends ns.brand(LangChainError, "model-abort") {
  readonly name = "ModelAbortError";
  readonly partialOutput?: AIMessageChunk;

  constructor(message: string, partialOutput?: AIMessageChunk) {
    super(message);
    this.partialOutput = partialOutput;
  }
}
```

### 用途

当模型调用被 `AbortController.signal` 中止时抛出。支持通过 `partialOutput` 传递已生成的部分内容（`AIMessageChunk`），便于：
- 展示已生成的不完整结果
- 实现"停止生成后保留已有内容"功能
- 调试中断前的输出状态

### 品牌标记层次

`ns.brand(LangChainError, "model-abort")` 创建了双重品牌：
- 继承了 `LangChainError` 的命名空间标记（即 `LangChainError.isInstance()` 也能识别 `ModelAbortError` 实例）
- 附加了 `"model-abort"` 子标记，使 `ModelAbortError.isInstance()` 只匹配此特定错误类型

### 使用方式

```typescript
try {
  await model.invoke(input, { signal: abortController.signal });
} catch (err) {
  if (ModelAbortError.isInstance(err)) {
    if (err.partialOutput) {
      console.log("Partial output before abort:", err.partialOutput.content);
    }
  } else {
    throw err;
  }
}
```

---

## `ContextOverflowError` 类

```typescript
export class ContextOverflowError extends ns.brand(
  LangChainError,
  "context-overflow"
) {
  readonly name = "ContextOverflowError";
  cause?: Error;

  constructor(message?: string) {
    super(message ?? "Input exceeded the model's context window.");
  }

  static fromError(obj: Error): ContextOverflowError {
    const error = new ContextOverflowError(obj.message);
    error.cause = obj;
    return error;
  }
}
```

### 用途

当输入 token 数超过模型上下文窗口限制时抛出。常见场景：
- 提示词 + 对话历史 + 系统指令超出 token 上限
- 批量处理时单条记录过长

### `fromError(obj)` 静态工厂方法

```typescript
// 将底层提供商的原始错误包装为标准 LangChain 错误
try {
  await openaiClient.createCompletion(params);
} catch (err) {
  if (err.code === "context_length_exceeded") {
    throw ContextOverflowError.fromError(err);
  }
}
```

`fromError` 的设计允许集成层将各提供商的原始错误（OpenAI 的 `context_length_exceeded`、Anthropic 的 `max_tokens` 错误等）统一转换为标准的 `ContextOverflowError`，同时通过 `cause` 字段保留原始错误信息。

### 默认消息

构造时若不传 `message`，默认为 `"Input exceeded the model's context window."`

---

## 错误类层次结构图

```
Error (内置)
└── LangChainError            [ns.brand(Error)]
    ├── ModelAbortError       [ns.brand(LangChainError, "model-abort")]
    └── ContextOverflowError  [ns.brand(LangChainError, "context-overflow")]
```

### `isInstance` 识别范围

| 检查方法 | LangChainError | ModelAbortError | ContextOverflowError |
|---------|---------------|-----------------|---------------------|
| `LangChainError.isInstance(e)` | ✓ | ✓ | ✓ |
| `ModelAbortError.isInstance(e)` | ✗ | ✓ | ✗ |
| `ContextOverflowError.isInstance(e)` | ✗ | ✗ | ✓ |

---

## 自定义错误扩展

新增 LangChain 错误应继承 `LangChainError`（不再使用 `addLangChainErrorFields`）：

```typescript
import { ns } from "@langchain/core/errors";
import { LangChainError } from "@langchain/core/errors";

// 直接继承 LangChainError
export class RateLimitError extends ns.brand(LangChainError, "rate-limit") {
  readonly name = "RateLimitError";
  readonly retryAfter?: number;

  constructor(message: string, retryAfter?: number) {
    super(message);
    this.retryAfter = retryAfter;
  }
}
```

---

## 与其他文件的关系

- **`utils/namespace.ts`**：`ns.brand()` 和 `isInstance()` 的来源，Symbol.for 跨版本识别机制。
- **`messages/ai.ts`**：`AIMessageChunk` 类型，`ModelAbortError.partialOutput` 的类型。
- **各集成包**：调用模型 API 时捕获提供商错误，转换为标准 LangChain 错误类型抛出。
- **`utils/async_caller.ts`**：`AsyncCaller` 在 `STATUS_NO_RETRY` 判断中使用错误状态码，可能与这些错误类交互。
