# utils/types/index.ts — 工具类型索引

## 概述

`utils/types/index.ts` 是 utils 模块的类型索引文件，重导出 `zod.ts` 中的所有类型，并定义了一些通用的工具类型别名。

---

## 导出内容

### 重导出 Zod 工具

```typescript
export * from "./zod.js";
```

将 `utils/types/zod.ts` 中定义的所有 Zod 相关类型、接口和函数全部重导出。

---

### `StringWithAutocomplete<T>`

```typescript
export type StringWithAutocomplete<T> = T | (string & Record<never, never>);
```

一个特殊类型技巧：让 IDE 提供 `T` 的自动补全选项，同时允许任意字符串值。

**用途示例**：
```typescript
type ModelName = StringWithAutocomplete<"gpt-4" | "gpt-3.5-turbo">;
// IDE 会提示 "gpt-4" 和 "gpt-3.5-turbo"，但也接受任意字符串
```

---

### `InputValues<K extends string>`

```typescript
export type InputValues<K extends string = string> = Record<K, any>;
```

链（Chain）的输入值类型，键为字符串，值为任意类型。

---

### `PartialValues<K extends string>`

```typescript
export type PartialValues<K extends string = string> = Record<
  K,
  string | (() => Promise<string>) | (() => string)
>;
```

提示词模板的部分填充值类型。值可以是：
- 静态字符串
- 同步函数（返回字符串）
- 异步函数（返回 Promise<string>）

用于 `PromptTemplate.partial()`，支持惰性计算的动态值（如当前时间戳）。

---

### `ChainValues`

```typescript
export type ChainValues = Record<string, any>;
```

链（Chain）中流通的通用值类型，键为字符串，值为任意类型。

---

## 与其他文件的关系

- **`utils/types/zod.ts`**：提供 Zod v3/v4 兼容层类型，通过此文件统一导出。
- **`prompts/`**：`PartialValues` 类型在提示词模板中广泛使用。
- **`chains/`**（间接）：`InputValues` 和 `ChainValues` 是链式调用的基础类型。
