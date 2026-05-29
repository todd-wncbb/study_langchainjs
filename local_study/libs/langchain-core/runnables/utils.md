# utils.ts — Runnable 工具函数

**文件路径**: `libs/langchain-core/src/runnables/utils.ts`

## 概述

该文件提供了两类工具：
1. 运行时类型检测（`isRunnableInterface`）
2. 流事件过滤器（`_RootEventFilter`）
3. 字符串编码工具（`toBase64Url`）

---

## 函数与类详解

### `isRunnableInterface`

```typescript
export function isRunnableInterface(thing: any): thing is RunnableInterface {
  return thing ? thing.lc_runnable : false;
}
```

通过检测对象上的 `lc_runnable` 属性来判断是否为 `RunnableInterface` 实现。

**实现细节**：
- `Runnable` 基类将 `lc_runnable` 设为 `true`（protected 字段）
- 这是一种轻量级的鸭子类型检测，避免了 `instanceof` 在不同模块版本间失效的问题
- 在 `_coerceToRunnable` 函数中广泛使用，用于区分函数、普通对象和 Runnable 实例

---

### `_RootEventFilter`

```typescript
export class _RootEventFilter {
  includeNames?: string[];
  includeTypes?: string[];
  includeTags?: string[];
  excludeNames?: string[];
  excludeTypes?: string[];
  excludeTags?: string[];
  
  includeEvent(event: StreamEvent, rootType: string): boolean
}
```

**用途**：在 `streamEvents` v1 实现中过滤根 Runnable 产生的事件。这是一个内部辅助类，注释中标注了 `TODO: Refactor and remove`。

#### `includeEvent` 方法逻辑

采用**包含优先、排除最终确认**的两阶段过滤逻辑：

```
第一阶段（包含判断）：
  如果没有任何 include 过滤器 → 默认包含
  如果名称在 includeNames 中 → 包含
  如果 rootType 在 includeTypes 中 → 包含
  如果事件标签与 includeTags 有交集 → 包含

第二阶段（排除判断）：
  如果名称在 excludeNames 中 → 排除
  如果 rootType 在 excludeTypes 中 → 排除
  如果事件标签与 excludeTags 有交集 → 排除（所有标签都不在排除列表中才保留）
```

**注意**：`includeTypes` 的匹配目标是 `rootType`（Runnable 的类型字符串，如 `"chain"`、`"llm"` 等），而非 `event.event` 字符串（如 `"on_chain_start"`）。

#### 使用示例

```typescript
// 只保留名为 "myChain" 的事件，排除所有 debug 标签的事件
const filter = new _RootEventFilter({
  includeNames: ["myChain"],
  excludeTags: ["debug"],
});

filter.includeEvent(event, "chain"); // true/false
```

---

### `toBase64Url`

```typescript
export const toBase64Url = (str: string): string => {
  const encoded = btoa(str);
  return encoded.replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");
};
```

将字符串编码为 **URL 安全的 Base64**（Base64url）格式：
- `+` → `-`
- `/` → `_`
- 移除末尾的 `=` 填充

**用途**：在 `graph_mermaid.ts` 中将 Mermaid 图表语法编码后拼入 `mermaid.ink` 的 URL 参数中，用于在线渲染图表为图片。

```typescript
// 在 graph_mermaid.ts 中的使用
const mermaidSyntaxEncoded = toBase64Url(mermaidSyntax);
const imageUrl = `https://mermaid.ink/img/${mermaidSyntaxEncoded}?bgColor=...`;
```

---

## 设计说明

`lc_runnable` 标记的设计选择体现了 LangChain 的模块化哲学：通过轻量级标记属性进行类型检测，而非依赖 JavaScript 的原型链，使得不同打包版本、不同模块实例之间的类型检测依然可靠。
