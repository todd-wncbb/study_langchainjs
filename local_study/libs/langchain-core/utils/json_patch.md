# json_patch.ts — JSON Patch 操作

## 概述

`utils/json_patch.ts` 是一个极简的重导出模块，将 `fast-json-patch` 库的核心功能暴露出来。

---

## 导出内容

```typescript
export {
  compare,
  type Operation,
  applyPatch,
} from "./fast-json-patch/index.js";
```

| 导出项 | 类型 | 说明 |
|-------|------|------|
| `compare` | 函数 | 比较两个对象，生成使 `source` 变为 `target` 所需的 JSON Patch 操作列表 |
| `Operation` | 类型 | JSON Patch 操作的类型定义（RFC 6902 规范） |
| `applyPatch` | 函数 | 将 JSON Patch 操作列表应用到一个对象上 |

---

## JSON Patch 简介

JSON Patch（[RFC 6902](https://datatracker.ietf.org/doc/html/rfc6902)）定义了一种 JSON 文档的差异格式，支持以下操作类型：

```json
[
  { "op": "add",     "path": "/name",        "value": "Alice" },
  { "op": "remove",  "path": "/old_field"                     },
  { "op": "replace", "path": "/count",        "value": 42     },
  { "op": "move",    "from": "/src",          "path": "/dest" },
  { "op": "copy",    "from": "/src",          "path": "/dest" },
  { "op": "test",    "path": "/status",       "value": "ok"   }
]
```

---

## 在 LangChain 中的应用

JSON Patch 主要用于 **LangGraph 的状态管理**：

- 当链式调用产生状态更新时，使用 `compare` 生成增量 patch，而非传输完整状态对象。
- 接收端使用 `applyPatch` 将 patch 应用到本地状态，实现高效的状态同步。
- 在流式场景中，每个步骤的输出可以用 patch 形式表达，减少传输量。

---

## 与其他文件的关系

- **`tracers/log_stream.ts`**（间接）：流式追踪器在处理 RunState 更新时可能使用 JSON Patch 格式。
- **LangGraph**（间接）：该包是 LangGraph 状态差异计算的基础工具。
