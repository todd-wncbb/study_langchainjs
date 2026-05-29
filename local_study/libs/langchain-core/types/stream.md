# types/stream.ts — 流类型定义

## 概述

`types/stream.ts` 是流相关类型的公共导出接口，重导出来自内部模块的类型定义。

---

## 内容

```typescript
// Make this a type to override ReadableStream's async iterator type
export { type IterableReadableStreamInterface } from "./_internal.js";

export {
  type StreamEvent,
  type StreamEventData,
} from "../tracers/event_stream.js";
```

---

## 导出类型

### `IterableReadableStreamInterface<T>`（重导出）

```typescript
type IterableReadableStreamInterface<T> = ReadableStream<T> & AsyncIterable<T>;
```

来自 `types/_internal.ts`，通过此文件公开导出。使用 `type` 关键字导出是为了在 `web-streams-polyfill` 等提供不兼容类型声明的环境中，能够正确覆盖 `ReadableStream` 的类型。

### `StreamEvent` 和 `StreamEventData`（重导出）

来自 `tracers/event_stream.ts`，描述 LangChain 流式事件的结构。这些类型用于 `streamEvents()` API 中，描述链式调用过程中各组件产生的事件。

---

## 设计说明

此文件作为流类型的统一公共入口，避免用户直接依赖内部路径（`types/_internal.ts`）或追踪系统路径（`tracers/event_stream.ts`）。

`_internal.ts` 中的类型使用 `type` 重导出是刻意为之：`import type` 确保它只在编译时存在，不影响运行时，并允许 TypeScript 在类型兼容时进行结构比较而非名义比较。

---

## 与其他文件的关系

- **`types/_internal.ts`**：`IterableReadableStreamInterface` 的定义来源。
- **`utils/stream.ts`**：`IterableReadableStream` 实现了 `IterableReadableStreamInterface`。
- **`tracers/event_stream.ts`**：`StreamEvent` 等类型的定义来源。
