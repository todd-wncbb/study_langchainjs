# types/_internal.ts — 内部类型定义

## 概述

`types/_internal.ts` 定义了内部使用的 `IterableReadableStreamInterface` 类型，是一个**仅供内部使用**的类型文件。

---

## 内容

```typescript
// Make this a type to override ReadableStream's async iterator type in case
// the popular web-streams-polyfill is imported - the supplied types
// in that case don't quite match.
export type IterableReadableStreamInterface<T> = ReadableStream<T> & AsyncIterable<T>;
```

---

## `IterableReadableStreamInterface<T>` 类型

一个交叉类型，同时满足：
- `ReadableStream<T>`：Web 标准 Streams API 的可读流
- `AsyncIterable<T>`：支持 `for await...of` 语法的异步可迭代对象

**为什么用交叉类型而不是直接使用 `ReadableStream`？**

`ReadableStream` 在 Web 标准中实现了 `AsyncIterable`，但 `web-streams-polyfill` 等 polyfill 库提供的类型声明可能不完全匹配原生类型。通过定义这个独立的交叉类型，并明确用 `import type` 导入，TypeScript 使用结构比较而非名义比较，从而兼容不同来源的 `ReadableStream` 实现。

---

## 使用规范

文件注释明确说明：**项目内部应始终从此文件导入 `IterableReadableStreamInterface`**，而不是从 `utils/stream.ts`（那里的导出是为了向后兼容）。

`utils/stream.ts` 中的重导出：
```typescript
// 向后兼容重导出，项目内部勿用
// Do NOT import this type from this file inside the project.
export type { IterableReadableStreamInterface };
```

---

## 与其他文件的关系

- **`utils/stream.ts`**：`IterableReadableStream` 实现此接口。
- **`types/stream.ts`**：通过公共导出接口暴露此类型。
- **内部模块**：需要类型时直接从此文件导入，保证类型一致性。
