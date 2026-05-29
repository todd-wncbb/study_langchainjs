# load/index.ts — 反序列化引擎（load 函数）

## 概述

`load/index.ts` 实现了 LangChain 对象的**反序列化**（从 JSON 重建对象），是 `serializable.ts` 中 `toJSON()` 的逆过程。

**安全警告**：`load()` 会实例化类并调用构造函数，绝对不能对不受信任的用户输入调用此函数。详见文件中的安全威胁模型说明。

---

## `LoadOptions` 接口

```typescript
export interface LoadOptions {
  secretsMap?: SecretMap;           // 密钥映射（key: 密钥ID, value: 密钥值）
  secretsFromEnv?: boolean;          // 是否从环境变量读取密钥（默认 false）
  optionalImportsMap?: OptionalImportMap; // 扩展的可选模块映射
  optionalImportEntrypoints?: string[];   // 允许的额外命名空间
  importMap?: Record<string, unknown>;    // langchain 命名空间的扩展映射
  maxDepth?: number;                 // 最大递归深度（默认 50）
}
```

---

## 核心函数：`load<T>(text, options?): Promise<T>`

```typescript
export async function load<T>(text: string, options?: LoadOptions): Promise<T>
```

从 JSON 字符串加载 LangChain 对象。

**内部实现**：

1. `JSON.parse(text)` 解析 JSON
2. 创建 `ReviverContext`（包含所有选项和递归状态）
3. 调用 `reviver.call(context, json)` 递归重建对象

---

## 核心函数：`reviver(value)`（内部）

```typescript
async function reviver(this: ReviverContext, value: unknown): Promise<unknown>
```

递归处理每个 JSON 值，按以下顺序判断：

### 1. 基本类型 → 直接返回

非对象值（字符串、数字、布尔值、null）直接返回。

### 2. 数组 → 递归处理每个元素

```typescript
if (Array.isArray(value)) {
  return Promise.all(value.map((v, i) => reviver.call(..., v)));
}
```

### 3. 转义对象 → 解包返回用户数据

```typescript
if (isEscapedObject(record)) {
  return unescapeValue(record);  // 返回 __lc_escaped__ 中包裹的原始数据
}
```

序列化时包含 `lc` 键的用户数据会被转义为 `{"__lc_escaped__": {...}}`，反序列化时直接解包，**不会被当作 LC 对象处理**。

### 4. 密钥对象 → 从 secretsMap 或环境变量读取

```typescript
if (record.lc === 1 && record.type === "secret") {
  const [key] = serialized.id;
  if (key in secretsMap) return secretsMap[key];
  if (secretsFromEnv) return getEnvironmentVariable(key);
  throw new Error(`Missing secret "${key}"`);
}
```

### 5. `not_implemented` → 抛出错误

无法反序列化（如函数、自定义类）的对象会抛出明确的错误信息。

### 6. `constructor` → 实例化对象

这是最复杂的分支：

```typescript
if (record.lc === 1 && record.type === "constructor") {
  const [name, ...namespace] = serialized.id.slice().reverse();
  // ...

  // 查找导入映射
  const importMaps = { langchain_core: coreImportMap, langchain: importMap };
  // 处理可选导入（社区包等）
  // 查找最长匹配的命名空间
  do {
    importMapKey = namespace.join("__");
    if (importMapKey in finalImportMap) break;
    namespace.pop();
  } while (namespace.length > 0);

  // 获取构造函数
  const builder = module[name] ?? Object.values(module).find(
    v => get_lc_unique_name(v) === name
  );

  // 递归反序列化 kwargs
  const kwargs = await reviver.call(context, serialized.kwargs);

  // 构造对象
  const instance = new builder(
    mapKeys(kwargs, keyFromJson, combineAliasesAndInvert(builder))
  );

  // 修复压缩环境下的类名
  Object.defineProperty(instance.constructor, "name", { value: name });
  return instance;
}
```

### 7. 普通对象 → 递归处理每个值

---

## 命名空间解析

序列化时 `id` 的格式如 `["langchain_core", "messages", "ai", "AIMessage"]`。

反序列化时：
1. 最后一个元素是类名（`"AIMessage"`）
2. 其余是命名空间路径（`["langchain_core", "messages", "ai"]`）

查找导入映射的策略：
- **langchain_core**：使用 `coreImportMap`（`load/import_map.ts` 中静态生成的映射）
- **langchain**：使用用户传入的 `importMap`
- **可选导入**（如社区包）：从 `optionalImportsMap` 中查找

命名空间 `["messages", "ai"]` 转换为导入映射键 `"messages__ai"`（双下划线分隔）。支持查找最长前缀匹配。

---

## 安全机制

### 深度限制

```typescript
if (depth > maxDepth) {
  throw new Error(`Maximum recursion depth (${maxDepth}) exceeded...`);
}
```

防止深度嵌套的 JSON 触发栈溢出（DoS 攻击）。

### 注入防护

通过转义机制（`__lc_escaped__`）防止用户数据中的 `lc` 键被误解析为 LC 对象。

### 类实例化范围限制

只有在 `import_map.ts` 中静态注册的类，或用户通过 `importMap` / `optionalImportsMap` 显式提供的类，才能被实例化。

---

## 辅助函数：`combineAliasesAndInvert(constructor)`

收集构造函数原型链上所有 `lc_aliases`，并将 snake_case 键映射回 camelCase（序列化时是正向映射，反序列化时需要反转）。

---

## 与其他文件的关系

- **`load/serializable.ts`**：`toJSON` 的逆过程。
- **`load/import_map.ts`**：提供 `coreImportMap`，是 langchain-core 所有可反序列化类的映射表。
- **`load/import_constants.ts`**：可选导入的命名空间白名单。
- **`load/map_keys.ts`**：`keyFromJson`（snake_case → camelCase）和 `mapKeys`。
- **`load/validation.ts`**：`isEscapedObject`、`unescapeValue`。
