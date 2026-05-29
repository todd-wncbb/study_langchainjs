# namespace.ts — 层级 Symbol 品牌化（命名空间工具）

## 概述

`utils/namespace.ts` 提供了一个基于 `Symbol` 的层级品牌化（Branding）系统，用于对类进行命名空间标记，并实现跨包边界、跨版本的 `instanceof` 替代方案。

---

## 核心问题：`instanceof` 的局限性

在 Node.js 生态中，如果同一个包被加载了多次（不同版本或不同路径），两份代码中的类实例不能通过 `instanceof` 互相识别（因为它们的构造函数不是同一个对象）。Symbol 品牌化方案通过在对象上写入一个全局 `Symbol.for(path)` 标记，绕过了这个限制：只要使用相同的 symbol 路径，无论来自哪个包版本都能识别。

---

## 接口：`Namespace`

```typescript
export interface Namespace {
  brand<TBase extends Constructor>(Base: TBase, marker?: string): BrandedClass<TBase>;
  sub(childPath: string): Namespace;
  isInstance(obj: unknown): boolean;
}
```

### `brand(Base, marker?): BrandedClass<TBase>`

创建一个继承自 `Base` 的子类，并在其 prototype 上写入 symbol 标记：
- **无 marker**：使用命名空间自身的 symbol（`Symbol.for(path)`）
- **有 marker**：使用带标记的 symbol（`Symbol.for("path.marker")`）

子类自动获得 `static isInstance(obj): boolean` 方法。

### `sub(childPath): Namespace`

创建子命名空间，路径为 `"${当前路径}.${childPath}"`。

### `isInstance(obj): boolean`

检测对象是否携带此命名空间的 symbol（通过 `symbol in obj` 检测，会遍历原型链）。

---

## 函数：`createNamespace(path): Namespace`

```typescript
export function createNamespace(path: string): Namespace
```

创建一个 symbol 命名空间。每个命名空间层级对应一个 `Symbol.for(path)`。

**层级继承的工作方式**：

```typescript
const langchain = createNamespace("langchain");
const errorNs = langchain.sub("error");  // Symbol.for("langchain.error")
const googleNs = errorNs.sub("google");  // Symbol.for("langchain.error.google")

class LangChainError extends errorNs.brand(Error) {}
// LangChainError.prototype 上有 Symbol.for("langchain.error") = true

class GoogleError extends googleNs.brand(LangChainError) {}
// GoogleError.prototype 上有 Symbol.for("langchain.error.google") = true
// 同时继承 LangChainError.prototype 的 symbol

const err = new GoogleError("msg");
LangChainError.isInstance(err); // true（检测 "langchain.error" symbol，原型链上有）
GoogleError.isInstance(err);    // true（检测 "langchain.error.google" symbol）
```

**关键**：`symbol in obj` 会沿原型链查找，所以子类实例会被父类的 `isInstance` 识别。每个层级只在自己的 prototype 上写入自己的 symbol，父级 symbol 通过继承自动获得。

---

## 全局命名空间

```typescript
export const ns = createNamespace("langchain");
```

LangChain 根命名空间，被 `errors/index.ts` 用于创建错误层级：

```typescript
export const ns = baseNs.sub("error");  // "langchain.error"
export class LangChainError extends ns.brand(Error) {}
export class ModelAbortError extends ns.brand(LangChainError, "model-abort") {}
```

---

## 类型辅助

- **`Constructor`**：抽象构造函数类型
- **`BrandedClass<TBase>`**：原始类与多态 `isInstance` 类型守卫的交叉类型
- **`IsInstanceFn`**：泛型 `isInstance` 的类型，通过 `this` 参数实现多态（`TypeStatic.isInstance(obj)` 将 `obj` 缩窄为 `InstanceType<TypeStatic>`）

---

## 与其他文件的关系

- **`errors/index.ts`**：使用 `ns.sub("error")` 和 `ns.brand()` 构建整个错误类层级。
- **`utils/namespace.ts` → `errors/index.ts`**：这是目前的主要使用场景，未来可能扩展到其他需要跨包 `isInstance` 的类。
