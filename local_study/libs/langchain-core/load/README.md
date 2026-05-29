# load 模块总览

`load/` 目录实现了 LangChain 对象的完整序列化/反序列化体系，是框架持久化和跨进程传输对象的基础。

---

## 模块一览

| 文件 | 功能 | 重要程度 |
|------|------|---------|
| [serializable.md](./serializable.md) | 可序列化基类（toJSON、lc_namespace、lc_secrets 等） | ★★★★★ |
| [index.md](./index.md) | 反序列化引擎（load 函数，reviver 递归重建） | ★★★★★ |
| [validation.md](./validation.md) | 序列化安全（转义含 lc 键的用户数据） | ★★★★☆ |
| [map_keys.md](./map_keys.md) | camelCase ↔ snake_case 键名转换 | ★★★☆☆ |
| [import_map.md](./import_map.md) | 自动生成的类注册映射表 | ★★★☆☆ |
| [import_type.md](./import_type.md) | 可选导入和密钥映射类型定义 | ★★☆☆☆ |
| [import_constants.md](./import_constants.md) | 可选导入命名空间白名单 | ★★☆☆☆ |

---

## 序列化全流程

### 序列化（`toJSON`）

```
LangChain 对象
  → 收集 lc_kwargs 中的字段（读取实例当前值）
  → 遍历原型链收集 lc_aliases / lc_secrets / lc_attributes
  → 对每个 kwargs 值调用 escapeIfNeeded（防注入）
  → 用 secret 占位符替换密钥值
  → 应用 lc_aliases 和 keyToJson 转换键名
  → 输出 { lc: 1, type: "constructor", id: [...], kwargs: {...} }
```

### 反序列化（`load`）

```
JSON 字符串
  → JSON.parse
  → reviver 递归处理
      ├── 遇到 __lc_escaped__ → 解包返回用户数据
      ├── 遇到 type: "secret" → 从 secretsMap 或环境变量读取密钥
      ├── 遇到 type: "not_implemented" → 抛出错误
      └── 遇到 type: "constructor"
            → 从 id 解析命名空间和类名
            → 在 import_map 中查找构造函数
            → 递归反序列化 kwargs
            → new Constructor(mapKeys(kwargs, keyFromJson, aliases))
```

---

## 关键属性速查

子类需要在 `Serializable` 基类基础上实现/覆盖：

| 属性/方法 | 必须 | 说明 |
|----------|------|------|
| `lc_namespace` | 是 | 模块路径，如 `["langchain_core", "messages"]` |
| `lc_serializable` | 否 | 默认 `false`，设置为 `true` 启用序列化 |
| `static lc_name()` | 否 | 类的序列化名称，用于处理混淆/别名 |
| `lc_secrets` | 否 | 密钥字段映射，格式 `{ "apiKey": "OPENAI_API_KEY" }` |
| `lc_aliases` | 否 | 键名别名，格式 `{ "modelName": "model_name" }` |
| `lc_attributes` | 否 | 额外序列化的属性（非 kwargs 中的字段） |
| `lc_serializable_keys` | 否 | 白名单，只序列化这些键 |

---

## 安全注意事项

1. **绝不对不受信任的输入调用 `load()`**：`load()` 会实例化类并调用构造函数，具备代码执行能力。
2. **`secretsFromEnv: false`（默认）**：不从环境变量读取密钥，只接受 `secretsMap` 中显式提供的密钥。
3. **`importMap` 范围最小化**：每个添加到 `importMap` 的条目都扩大了可被实例化的类范围。
4. **深度限制**（默认 50）：防止深度嵌套 JSON 触发栈溢出。
