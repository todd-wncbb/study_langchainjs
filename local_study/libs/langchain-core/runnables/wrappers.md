# wrappers.ts — HTTP 事件流包装器

**文件路径**: `libs/langchain-core/src/runnables/wrappers.ts`

## 概述

该文件只有一个函数 `convertToHttpEventStream`，用于将异步生成器转换为符合 **Server-Sent Events（SSE）** 标准的 HTTP 流响应。这是实现 LangChain 应用服务端推送流式输出的关键工具。

---

## `convertToHttpEventStream` 函数

```typescript
export function convertToHttpEventStream(
  stream: AsyncGenerator
): IterableReadableStream<Uint8Array>
```

将任意 `AsyncGenerator`（通常是 `streamEvents` 或 `streamLog` 的输出）转换为 SSE 格式的 `ReadableStream<Uint8Array>`。

### 实现

```typescript
export function convertToHttpEventStream(stream: AsyncGenerator) {
  const encoder = new TextEncoder();
  const finalStream = new ReadableStream<Uint8Array>({
    async start(controller) {
      for await (const chunk of stream) {
        controller.enqueue(
          encoder.encode(`event: data\ndata: ${JSON.stringify(chunk)}\n\n`)
        );
      }
      controller.enqueue(encoder.encode("event: end\n\n"));
      controller.close();
    },
  });
  return IterableReadableStream.fromReadableStream(finalStream);
}
```

### 输出格式

每个事件数据的格式：
```
event: data
data: {"event":"on_chain_start","name":"RunnableSequence",...}

event: data
data: {"event":"on_llm_stream","name":"ChatOpenAI","data":{"chunk":"Hello"}}

event: end

```

这是标准的 SSE 格式（Server-Sent Events，[MDN 文档](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)）：
- 每条消息由两行组成：`event: <eventType>` 和 `data: <jsonData>`
- 消息之间用空行分隔
- 流结束时发送 `event: end` 信号

### 使用场景

在 `Runnable.streamEvents` 中，当传递 `encoding: "text/event-stream"` 选项时调用：

```typescript
// 在 base.ts 中
streamEvents(input, options) {
  // ...
  if (options.encoding === "text/event-stream") {
    return convertToHttpEventStream(stream);  // 转换为 SSE 字节流
  } else {
    return IterableReadableStream.fromAsyncGenerator(stream);  // 保持对象格式
  }
}
```

---

## 在 Web 框架中的典型用法

### Next.js / Edge Runtime

```typescript
import { NextRequest, NextResponse } from "next/server";
import { ChatOpenAI } from "@langchain/openai";
import { PromptTemplate } from "@langchain/core/prompts";
import { StringOutputParser } from "@langchain/core/output_parsers";

const chain = PromptTemplate.fromTemplate("Tell me a joke about {topic}")
  .pipe(new ChatOpenAI({}))
  .pipe(new StringOutputParser());

export async function POST(req: NextRequest) {
  const { topic } = await req.json();
  
  // 获取 SSE 字节流
  const stream = chain.streamEvents(
    { topic },
    {
      version: "v2",
      encoding: "text/event-stream",  // 转换为 SSE 格式
    }
  );
  
  return new Response(stream, {
    headers: {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache",
      "Connection": "keep-alive",
    },
  });
}
```

### 客户端消费

```javascript
const response = await fetch("/api/chat", {
  method: "POST",
  body: JSON.stringify({ topic: "cats" }),
});

const reader = response.body.getReader();
const decoder = new TextDecoder();

while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  
  const text = decoder.decode(value);
  // 解析 SSE 格式
  const lines = text.split("\n");
  for (const line of lines) {
    if (line.startsWith("data: ")) {
      const event = JSON.parse(line.slice(6));
      if (event.event === "on_llm_stream") {
        process.stdout.write(event.data.chunk.content);
      }
    }
  }
}
```

---

## `TextEncoder` 的跨环境兼容性

`TextEncoder` 是 Web API（也在 Node.js 11+ 的 `util` 模块中可用），在现代 JavaScript 运行时（浏览器、Node.js、Deno、Bun、边缘计算等）中均可使用，无需额外 polyfill。

---

## 设计说明

该函数非常简洁，仅负责格式转换，不涉及任何 Runnable 逻辑。它将流的内容完全编码为 JSON 字符串——这意味着 `StreamEvent` 对象中的所有字段都需要 JSON 可序列化，复杂对象（如 `BaseMessage` 实例）应确保有正确的 JSON 序列化实现。
