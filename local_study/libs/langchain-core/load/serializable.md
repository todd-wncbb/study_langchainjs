# serializable.ts — 可序列化基类（核心序列化机制）

## 概述

`load/serializable.ts` 定义了 LangChain 对象序列化体系的基础。`Serializable` 抽象类是几乎所有 LangChain 核心对象（LLM、ChatModel、PromptTemplate、Tool 等）的共同基类，提供了将对象转换为可存储/传输的 JSON 格式，以及支持反序列化重建的机制。

---

## 序列化输出格式

### `BaseSerialized<T>` 接口

所有序列化输出的共同基础字段：

```typescript
interface BaseSerialized<T extends string> {
  lc: number;      // 版本号，固定为 1
  type: T;         // "constructor" | "secret" | "not_implemented"
  id: string[];    // 类路径，如 ["langchain_core", "messages", "ai", "AIMessage"]
  name?: string;
  graph?: Record<string, any>;
}
```

### 三种序列化结果

| 类型 | 接口 | 含义 |
|------|------|------|
| `"constructor"` | `SerializedConstructor` | 正常可序列化对象，含 `kwargs` |
| `"secret"` | `SerializedSecret` | 密钥占位符（不含实际密钥值） |
| `"not_implemented"` | `SerializedNotImplemented` | 不支持序列化的对象 |

---

## 抽象类：`Serializable`

### 核心属性

#### `lc_serializable: boolean`

默认 `false`，子类设置为 `true` 表示"此类支持序列化"。如果为 `false`，`toJSON()` 会返回 `"not_implemented"` 格式。

#### `lc_kwargs: SerializedFields`

存储构造函数参数的副本，是序列化的数据来源。在构造函数中赋值：

```typescript
constructor(kwargs?: SerializedFields, ..._args: never[]) {
  if (this.lc_serializable_keys !== undefined) {
    // 只保留白名单中的键
    this.lc_kwargs = Object.fromEntries(
      Object.entries(kwargs || {}).filter(([key]) =>
        this.lc_serializable_keys?.includes(key)
      )
    );
  } else {
    this.lc_kwargs = kwargs ?? {};
  }
}
```

#### `abstract lc_namespace: string[]`

**必须实现**，定义对象的模块路径：
- `["langchain_core", "messages", "ai"]`（AIMessage）
- `["langchain_core", "prompts", "chat"]`（ChatPromptTemplate）

这是反序列化时查找对应类的依据。

---

### 静态方法：`static lc_name(): string`

```typescript
static lc_name(): string {
  return this.name;  // 默认返回类名
}
```

子类可以覆盖此方法提供别名或兼容旧版名称：

```typescript
static lc_name() {
  return "ChatOpenAI";  // 即使类被重命名也保持序列化兼容性
}
```

---

### Getter：`get lc_id(): string[]`

```typescript
get lc_id(): string[] {
  return [
    ...this.lc_namespace,
    get_lc_unique_name(this.constructor as typeof Serializable),
  ];
}
```

完整的唯一标识路径，如 `["langchain_core", "messages", "ai", "AIMessage"]`。

---

### Getter：`get lc_secrets`

```typescript
get lc_secrets(): { [key: string]: string } | undefined {
  return undefined;
}
```

密钥映射表。键是对象属性路径（如 `"openAIApiKey"`），值是环境变量名（如 `"OPENAI_API_KEY"`）：

```typescript
// ChatOpenAI 中的实现：
get lc_secrets() {
  return {
    "openAIApiKey": "OPENAI_API_KEY",
    "apiKey": "OPENAI_API_KEY",
  };
}
```

序列化时，密钥值会被替换为 `{ lc: 1, type: "secret", id: ["OPENAI_API_KEY"] }` 格式。

---

### Getter：`get lc_attributes`

额外需要序列化的属性，会与 `lc_kwargs` 合并。用于将计算属性包含在序列化输出中。

### Getter：`get lc_aliases`

属性名映射表，将 JS（camelCase）属性名映射为序列化格式（snake_case）名称，保持与 Python 版本的兼容性：

```typescript
get lc_aliases() {
  return {
    "modelName": "model_name",
    "openAIApiKey": "openai_api_key",
  };
}
```

### Getter：`get lc_serializable_keys`

可选的序列化字段白名单。如果设置，`lc_kwargs` 只保留这些键。

---

## 核心方法：`toJSON(): Serialized`

这是整个序列化机制的核心：

```typescript
toJSON(): Serialized {
  if (!this.lc_serializable) {
    return this.toJSONNotImplemented();
  }
  if (lc_kwargs is not a POJO) {
    return this.toJSONNotImplemented();
  }

  // 1. 收集 kwargs：从 lc_kwargs 的键出发，优先读取实例上的实际值
  const kwargs = Object.keys(this.lc_kwargs).reduce((acc, key) => {
    acc[key] = key in this ? this[key] : this.lc_kwargs[key];
    return acc;
  }, {});

  // 2. 遍历原型链，收集所有祖先类的 aliases、secrets、attributes
  for (let current = Object.getPrototypeOf(this); current; ...) {
    Object.assign(aliases, Reflect.get(current, "lc_aliases", this));
    Object.assign(secrets, Reflect.get(current, "lc_secrets", this));
    Object.assign(kwargs, Reflect.get(current, "lc_attributes", this));
  }

  // 3. 确保 secrets 字段（即使不在 lc_kwargs 中）也被包含
  Object.keys(secrets).forEach((keyPath) => { ... });

  // 4. 对 kwargs 中的嵌套对象进行转义（防止含 lc 键的用户对象与 LC 对象混淆）
  const escapedKwargs = escapeIfNeeded(kwargs, pathSet);

  // 5. 替换密钥值为占位符
  const kwargsWithSecrets = replaceSecrets(escapedKwargs, secrets);

  // 6. 将键名转换为 JSON 格式（camelCase → snake_case，或应用 aliases）
  const processedKwargs = mapKeys(kwargsWithSecrets, keyToJson, aliases);

  return {
    lc: 1,
    type: "constructor",
    id: this.lc_id,
    kwargs: processedKwargs,
  };
}
```

---

## 辅助函数

### `get_lc_unique_name(serializableClass): string`

```typescript
export function get_lc_unique_name(
  serializableClass: typeof Serializable
): string
```

获取类的唯一序列化名称。逻辑：如果子类覆盖了 `lc_name()`，返回 `lc_name()` 的结果；否则返回类的实际名称（`this.name`）。这确保即使在代码压缩（minification）后，序列化名称也保持稳定。

### `replaceSecrets(root, secretsMap)`

```typescript
function replaceSecrets(
  root: SerializedFields,
  secretsMap: { [key: string]: string }
): SerializedFields
```

递归将密钥路径对应的值替换为 secret 占位符格式 `{ lc: 1, type: "secret", id: [secretId] }`。支持嵌套路径（如 `"config.apiKey"`）。

---

## `SerializableLike` 接口（鸭子类型）

```typescript
export interface SerializableLike {
  lc_serializable: boolean;
  lc_secrets?: Record<string, string>;
  toJSON(): { lc: number; type: string; id: string[]; kwargs?: ... };
}
```

用于避免循环引用的鸭子类型接口，允许在不直接 `instanceof` 检测的情况下识别可序列化对象。

---

## 设计思路

### 为什么用"从 kwargs 反读实例属性"的方式？

在 `toJSON` 中，`acc[key] = key in this ? this[key] : this.lc_kwargs[key]`。这是因为子类可能对构造参数做了处理（如归一化），实例上的值比原始 kwargs 更准确。

### 为什么遍历原型链收集 aliases/secrets？

继承链中的每个类可能定义自己的 `lc_aliases` 和 `lc_secrets`，通过原型链遍历确保所有层级的定义都被收集（子类不需要重新声明父类已声明的内容）。

### `Reflect.get(current, "lc_aliases", this)` 而不是 `current.lc_aliases`？

使用 `Reflect.get` 并传入 `this` 作为 receiver，确保 getter 在 `this` 的上下文中执行（而不是在中间类的上下文），正确处理 getter 中对 `this` 的引用。

---

## 与其他文件的关系

- **`load/index.ts`**：反序列化时通过 `id` 重建对象，是 `toJSON` 的逆过程。
- **`load/map_keys.ts`**：`keyToJson`（camelCase → snake_case）和 `mapKeys` 在序列化中使用。
- **`load/validation.ts`**：`escapeIfNeeded` 和 `replaceSecrets` 处理嵌套对象。
- **几乎所有核心类**：`BaseLanguageModel`、`BaseChatModel`、`BasePromptTemplate` 等都继承自 `Serializable`。
