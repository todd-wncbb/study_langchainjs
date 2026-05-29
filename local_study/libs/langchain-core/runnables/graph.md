# graph.ts — Runnable 图结构

**文件路径**: `libs/langchain-core/src/runnables/graph.ts`

## 概述

该文件实现了 `Graph` 类，用于表示 Runnable 链的有向图结构。图中的节点（`Node`）代表各个 Runnable 或 Schema，边（`Edge`）代表数据流方向。主要用于：
1. **可视化**：通过 `drawMermaid`/`drawMermaidPng` 生成图表
2. **调试**：了解链的结构和数据流向
3. **LangGraph**：作为工作流图的基础数据结构

---

## 辅助函数

### `nodeDataStr`

```typescript
function nodeDataStr(id: string | undefined, data: RunnableInterface | RunnableIOSchema): string
```

获取节点的显示名称：
- 若 `id` 不是 UUID（自定义 ID），直接使用 `id` 作为标签
- 若 `data` 是 Runnable，使用其 `getName()` 并去掉 "Runnable" 前缀（如 `RunnableMap` → `Map`）
- 若 `data` 是 Schema，使用 `data.name ?? "UnknownSchema"`

### `nodeDataJson`

```typescript
function nodeDataJson(node: Node): Record<string, any>
```

将节点数据序列化为 JSON：
- Runnable 节点：`{ type: "runnable", data: { id: lc_id[], name: string } }`
- Schema 节点：`{ type: "schema", data: { ...jsonSchema, title: name } }`

---

## `Graph` 类

```typescript
export class Graph {
  nodes: Record<string, Node> = {};  // 以 ID 为键的节点字典
  edges: Edge[] = [];                // 有向边列表
}
```

### 构造函数

```typescript
constructor(params?: { nodes: Record<string, Node>; edges: Edge[] })
```

支持从现有节点和边数据直接构造（用于 `reid()` 等操作）。

---

### `toJSON` 方法

```typescript
toJSON(): Record<string, any>
```

序列化整个图为 JSON 格式，用于 LangSmith 追踪展示。

**重要细节**：为 UUID 节点生成稳定的数字 ID（`stableNodeIds`），避免每次序列化产生不同的 UUID，使得序列化结果可比较。

输出格式：
```json
{
  "nodes": [
    { "id": 0, "type": "runnable", "data": { "id": ["langchain_core", "..."], "name": "..." } },
    { "id": 1, "type": "schema", "data": { ... } }
  ],
  "edges": [
    { "source": 0, "target": 1 },
    { "source": 1, "target": 2, "data": "条件标签", "conditional": true }
  ]
}
```

---

### `addNode` 方法

```typescript
addNode(
  data: RunnableInterface | RunnableIOSchema,
  id?: string,
  metadata?: Record<string, any>
): Node
```

添加节点并返回创建的节点对象：
- 若提供自定义 `id` 但已存在，抛出错误
- 未提供 `id` 时自动生成 UUID v4
- `metadata` 字段在 Mermaid 图中会显示为节点标签的补充信息

---

### `removeNode` 方法

```typescript
removeNode(node: Node): void
```

删除节点，同时删除所有与其相关的边（source 或 target 为此节点的边）。

---

### `addEdge` 方法

```typescript
addEdge(source: Node, target: Node, data?: string, conditional?: boolean): Edge
```

添加有向边：
- 验证源节点和目标节点都存在于图中
- `data`：边的标签文本（在 Mermaid 图中显示在箭头上）
- `conditional`：若为 `true`，在 Mermaid 中渲染为虚线箭头

---

### `firstNode` 和 `lastNode`

```typescript
firstNode(): Node | undefined
lastNode(): Node | undefined
```

分别调用内部的 `_firstNode` 和 `_lastNode` 函数。

**`_firstNode` 实现**：找到没有入边的单一节点（不是任何边的目标）。若存在多个或零个，返回 `undefined`。

**`_lastNode` 实现**：找到没有出边的单一节点（不是任何边的源）。

这两个节点在 Mermaid 渲染中会被特殊处理（使用圆角矩形和不同颜色）。

---

### `extend` 方法

```typescript
extend(graph: Graph, prefix = ""): [Node | undefined, Node | undefined]
```

将另一个图的所有节点和边合并入当前图（**不会**自动连接两个图）。

**前缀处理**：
- 若源图的所有节点 ID 都是 UUID，则不添加前缀（UUID 已足够唯一）
- 否则用 `prefix:id` 格式添加前缀，避免与现有节点 ID 冲突

返回源图的第一个和最后一个节点（已更新前缀），便于调用者手动添加连接边。

---

### `trimFirstNode` 和 `trimLastNode`

```typescript
trimFirstNode(): void
trimLastNode(): void
```

用于图的修剪，在 `RunnableSequence.getGraph()` 中使用：

当多个子图依次合并时，相邻子图的"输出节点"和"输入节点"是重复的，需要裁剪掉：
```
[InputA] -> [RunnableA] -> [OutputA/InputB] -> [RunnableB] -> [OutputB]
                                ↑ 重复，需要裁剪
```

`trimFirstNode` 检查：若第一个节点存在，且去掉它后图中还有其他入口节点，则删除（说明它是中间节点）。

---

### `reid` 方法

```typescript
reid(): Graph
```

返回一个**新图**，将 UUID 节点 ID 替换为可读的节点名称（当名称唯一时）。

这使得 Mermaid 图中的节点 ID 更具可读性（如 `ChatOpenAI` 而非 `a1b2c3d4-...`）。若同名节点有多个，保留原 UUID。

---

### `drawMermaid` 方法

```typescript
drawMermaid(params?: {
  withStyles?: boolean;
  curveStyle?: string;
  nodeColors?: Record<string, string>;
  wrapLabelNWords?: number;
}): string
```

生成 Mermaid 图表语法字符串：
1. 调用 `reid()` 将节点 ID 替换为可读名称
2. 找出第一个和最后一个节点（用于特殊样式）
3. 委托给 `graph_mermaid.ts` 中的 `drawMermaid` 函数

默认节点颜色：
- 普通节点：`fill:#f2f0ff,line-height:1.2`（淡紫色）
- 第一个节点：`fill-opacity:0`（透明）
- 最后一个节点：`fill:#bfb6fc`（紫色）

---

### `drawMermaidPng` 方法

```typescript
async drawMermaidPng(params?: { ... }): Promise<Blob>
```

生成 PNG 图片（Blob），通过调用 `drawMermaidImage` 使用 `mermaid.ink` 在线 API 渲染。

---

## 图在 Runnable 链中的应用

每个 `Runnable` 都实现了 `getGraph(config?)` 方法：

```typescript
// 基类默认实现
getGraph(_?: RunnableConfig): Graph {
  const graph = new Graph();
  const inputNode = graph.addNode({ name: `${this.getName()}Input`, schema: z.any() });
  const runnableNode = graph.addNode(this);
  const outputNode = graph.addNode({ name: `${this.getName()}Output`, schema: z.any() });
  graph.addEdge(inputNode, runnableNode);
  graph.addEdge(runnableNode, outputNode);
  return graph;
}
```

`RunnableSequence.getGraph()` 覆盖了这个方法，递归构建每个步骤的子图并合并：

```typescript
// RunnableSequence 的实现
getGraph(config?) {
  const graph = new Graph();
  this.steps.forEach((step, index) => {
    const stepGraph = step.getGraph(config);
    if (index !== 0) stepGraph.trimFirstNode();      // 去掉输入 schema 节点
    if (index !== this.steps.length - 1) stepGraph.trimLastNode(); // 去掉输出 schema 节点
    graph.extend(stepGraph);
    if (currentLastNode) graph.addEdge(currentLastNode, stepFirstNode);
    currentLastNode = stepGraph.lastNode();
  });
  return graph;
}
```

这样，整个链的图结构就是所有步骤子图的串联，可以直观地展示数据流。
