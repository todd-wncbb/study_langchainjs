# load/validation.ts — 序列化安全验证（转义机制）

## 概述

`load/validation.ts` 实现了序列化过程中的**注入防护**机制：通过转义（escape）包含 `lc` 键的普通对象，防止用户数据被误解析为 LangChain 序列化对象。

---

## 问题背景

LangChain 序列化格式的标志是对象中存在 `lc` 键（如 `{ lc: 1, type: "constructor", ... }`）。如果用户数据（如传给工具的 metadata）中恰好也包含 `lc` 键，在反序列化时会被错误地当作 LC 对象处理，导致安全问题或运行错误。

**解决方案**：在序列化时检测这种情况，将含 `lc` 键的普通对象包装在 `__lc_escaped__` 信封中；反序列化时遇到 `__lc_escaped__` 则解包返回原始数据，**不进行 LC 对象处理**。

---

## 常量

```typescript
export const LC_ESCAPED_KEY = "__lc_escaped__";
```

转义信封的标记键名。

---

## 核心函数

### `needsEscaping(obj): boolean`

```typescript
export function needsEscaping(obj: Record<string, unknown>): boolean {
  return (
    "lc" in obj || (Object.keys(obj).length === 1 && LC_ESCAPED_KEY in obj)
  );
}
```

判断对象是否需要转义：
- 含有 `lc` 键 → 需要（否则被误认为 LC 对象）
- 只有 `__lc_escaped__` 一个键 → 需要（否则被误认为已转义的对象，双重解包）

### `escapeObject(obj): Record<string, unknown>`

```typescript
export function escapeObject(obj): { [LC_ESCAPED_KEY]: obj }
```

将对象包装为 `{ "__lc_escaped__": obj }`。

### `isEscapedObject(obj): boolean`

```typescript
export function isEscapedObject(obj): boolean {
  return Object.keys(obj).length === 1 && LC_ESCAPED_KEY in obj;
}
```

检测对象是否是一个转义信封。

---

## `escapeIfNeeded(value, pathSet?): unknown`

```typescript
export function escapeIfNeeded(
  value: unknown,
  pathSet: WeakSet<object> = new WeakSet()
): unknown
```

在 `Serializable.toJSON()` 中对 kwargs 值调用，递归处理嵌套对象：

- **Serializable 对象** → 保留原对象（`toJSON()` 会被 `JSON.stringify` 自动调用）
- **含 `lc` 键的普通对象** → 立即用 `escapeObject` 包装，**不递归进内部**
- **普通对象** → 递归处理每个值
- **数组** → 递归处理每个元素
- **基本类型** → 直接返回

**循环引用检测**：`pathSet` 跟踪当前处理路径上的所有祖先对象。如果对象已在路径中（循环引用），替换为 `not_implemented` 标记。注意：**共享引用**（同一对象出现在多个位置，但不形成环）不被视为循环引用，通过在处理完后删除 `pathSet` 中的条目来实现。

---

## `serializeValue(obj, pathSet?): unknown`

完整版的序列化值处理，在 `escapeIfNeeded` 的基础上增加了对 `Serializable` 对象的处理：遇到 Serializable 对象时调用 `serializeLcObject`（而不是保留原对象）。

### `serializeLcObject(obj, pathSet?)`

专门处理 Serializable 对象的序列化：调用 `toJSON()`，然后对 kwargs 中的每个值调用 `serializeValue`（跳过 secrets 字段）。

---

## `unescapeValue(obj): unknown`

```typescript
export function unescapeValue(obj: unknown): unknown
```

反序列化时使用，递归处理对象：
- 遇到 `__lc_escaped__` 信封 → 解包，**直接返回内部数据（不再递归解包）**
- 普通对象 → 递归处理每个值
- 数组 → 递归处理每个元素

注意：解包后的内部数据**不再进一步处理**，因为它是用户的原始数据，可能包含更多 `__lc_escaped__` 键但那是数据本身的一部分。

---

## 转义往返示例

**序列化**：
```
用户数据：{ lc: 1, myField: "value" }
           ↓ needsEscaping() = true
           ↓ escapeObject()
转义后：  { "__lc_escaped__": { lc: 1, myField: "value" } }
```

**反序列化**：
```
JSON：    { "__lc_escaped__": { lc: 1, myField: "value" } }
           ↓ isEscapedObject() = true
           ↓ unescapeValue()
原始数据：{ lc: 1, myField: "value" }  ← 直接返回，不被当作 LC 对象
```

---

## 与其他文件的关系

- **`load/serializable.ts`**：`toJSON` 方法调用 `escapeIfNeeded` 处理 kwargs 值。
- **`load/index.ts`**：`reviver` 函数首先检查 `isEscapedObject`，在其他 LC 对象检测之前处理。
