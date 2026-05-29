# utils 模块总览

`utils/` 目录包含 langchain-core 的基础工具函数集合，为整个框架提供底层支撑能力。

---

## 模块一览

| 文件 | 功能 | 重要程度 |
|------|------|---------|
| [async_caller.md](./async_caller.md) | 并发控制与指数退避重试 | ★★★★★ |
| [stream.md](./stream.md) | 异步流处理（concat、IterableReadableStream） | ★★★★★ |
| [env.md](./env.md) | 跨平台环境检测与环境变量读取 | ★★★★☆ |
| [types_zod.md](./types_zod.md) | Zod v3/v4 兼容层 | ★★★★☆ |
| [json_schema.md](./json_schema.md) | Schema → JSON Schema 转换（带缓存） | ★★★★☆ |
| [function_calling.md](./function_calling.md) | 工具 → OpenAI 函数/工具格式转换 | ★★★★☆ |
| [event_source_parse.md](./event_source_parse.md) | SSE 流解析器 | ★★★★☆ |
| [namespace.md](./namespace.md) | Symbol 层级品牌化系统 | ★★★☆☆ |
| [standard_schema.md](./standard_schema.md) | Standard Schema 规范支持 | ★★★☆☆ |
| [json.md](./json.md) | 部分 JSON 解析（流式 LLM 输出） | ★★★☆☆ |
| [math.md](./math.md) | 向量数学（余弦相似度、MMR） | ★★★☆☆ |
| [signal.md](./signal.md) | AbortSignal 工具函数 | ★★★☆☆ |
| [ssrf.md](./ssrf.md) | SSRF 防护（URL 安全校验） | ★★★☆☆ |
| [hash.md](./hash.md) | SHA-256 哈希（缓存键生成） | ★★☆☆☆ |
| [tiktoken.md](./tiktoken.md) | OpenAI tiktoken token 计数 | ★★☆☆☆ |
| [callbacks.md](./callbacks.md) | LangSmith 追踪开关检测 | ★★☆☆☆ |
| [json_patch.md](./json_patch.md) | JSON Patch（RFC 6902）操作 | ★★☆☆☆ |
| [context.md](./context.md) | 模板字符串格式化 | ★★☆☆☆ |
| [chunk_array.md](./chunk_array.md) | 数组分块（批量处理） | ★★☆☆☆ |
| [format.md](./format.md) | 消息格式转换类型定义 | ★★☆☆☆ |
| [types_index.md](./types_index.md) | 通用工具类型（InputValues 等） | ★★☆☆☆ |

---

## 关键依赖关系

```
async_caller
    ↑
embeddings / LLMs / tiktoken
    
stream (IterableReadableStream + concat)
    ↑
runnables / messages
    
env
    ↑
callbacks / load / singletons
    
types/zod (InteropZodType)
    ↑
json_schema → function_calling → 工具绑定

namespace
    ↑
errors/index.ts
```

---

## 设计原则

1. **零副作用**：大多数 utils 模块是纯函数，不维护全局状态（tiktoken 的模块级缓存是例外，有充分理由）。

2. **跨平台兼容**：通过 `env.ts` 抽象平台差异，所有 utils 函数在 Node.js、Deno、浏览器、Cloudflare Workers 上都能正常工作。

3. **内联关键依赖**：`js-sha256`、`ml-distance`、`fast-json-patch`、`js-tiktoken` 等被内联到项目中，避免外部依赖版本冲突。

4. **轻量接口代替真实类型**：`types/zod.ts` 用最小接口替代 Zod 真实类型，解决大型 monorepo 中的 TypeScript 性能问题。
