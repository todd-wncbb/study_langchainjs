# graph_mermaid.ts — Mermaid 图表生成器

**文件路径**: `libs/langchain-core/src/runnables/graph_mermaid.ts`

## 概述

该文件负责将 `Graph` 对象（节点和边）渲染为 Mermaid 图表语法字符串，以及通过 `mermaid.ink` API 将语法渲染为图片。

---

## 辅助函数

### `_escapeNodeLabel`

```typescript
function _escapeNodeLabel(nodeLabel: string): string {
  return nodeLabel.replace(/[^a-zA-Z-_0-9]/g, "_");
}
```

将节点标识符中不符合 Mermaid 语法的字符替换为下划线（Mermaid 节点 ID 只允许字母、数字、连字符和下划线）。注意这与节点的**显示标签**不同，ID 用于 Mermaid 语法中的唯一标识，显示标签可包含特殊字符。

### `_generateMermaidGraphStyles`

```typescript
function _generateMermaidGraphStyles(nodeColors: Record<string, string>): string
```

生成 `classDef` 样式定义：
```mermaid
classDef default fill:#f2f0ff,line-height:1.2;
classDef first fill-opacity:0;
classDef last fill:#bfb6fc;
```

---

## `drawMermaid` 函数

```typescript
export function drawMermaid(
  nodes: Record<string, Node>,
  edges: Edge[],
  config?: {
    firstNode?: string;
    lastNode?: string;
    curveStyle?: string;
    withStyles?: boolean;
    nodeColors?: Record<string, string>;
    wrapLabelNWords?: number;
  }
): string
```

**核心函数**，将图数据转换为 Mermaid 语法字符串。

### 参数说明

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `firstNode` | - | 第一个节点的 ID，使用圆角矩形样式（`:::first`） |
| `lastNode` | - | 最后一个节点的 ID，使用圆角矩形样式（`:::last`） |
| `curveStyle` | `"linear"` | 边的曲线样式（`"linear"`, `"basis"`, `"cardinal"` 等） |
| `withStyles` | `true` | 是否生成样式定义 |
| `nodeColors` | 默认配色方案 | 各样式类对应的 CSS 颜色 |
| `wrapLabelNWords` | `9` | 边标签超过多少词时自动换行 |

### 生成流程

#### 1. 初始化图头部

```javascript
// 有样式的版本
%%{init: {'flowchart': {'curve': 'linear'}}}%%
graph TD;

// 无样式的版本
graph TD;
```

#### 2. 添加节点定义（仅在 `withStyles` 为 `true` 时）

为每个节点生成定义行，格式根据节点类型而定：

```
普通节点:    nodeName(displayLabel)
第一个节点:  nodeName([displayLabel]):::first
最后一个节点: nodeName([displayLabel]):::last
```

若节点有 `metadata`，标签中会追加 HTML 格式的元数据：
```
nodeName(label<hr/><small><em>key = value</em></small>)
```

若标签以 Markdown 特殊字符（`*`、`_`、`` ` ``）包围，用 `<p>` 标签包裹以避免 Mermaid 解析问题。

#### 3. 边的分组与子图处理

这是最复杂的部分。边按**公共前缀**（节点 ID 中的 `:` 分隔符）分组，用于生成嵌套子图（LangGraph 中的子图会有如 `subgraph_name:node_name` 格式的 ID）。

```typescript
// 按公共前缀分组边
const edgeGroups: Record<string, Edge[]> = {};
for (const edge of edges) {
  const srcParts = edge.source.split(":");
  const tgtParts = edge.target.split(":");
  const commonPrefix = srcParts.filter((src, i) => src === tgtParts[i]).join(":");
  edgeGroups[commonPrefix].push(edge);
}
```

例如，若有节点 `subgraph1:nodeA` 和 `subgraph1:nodeB`，它们之间的边的公共前缀是 `subgraph1`，会被渲染在同一个子图中：

```mermaid
subgraph subgraph1
  nodeA --> nodeB
end
```

#### 4. 边标签的格式化

```typescript
// 普通边
" --> "

// 有标签的普通边
" -- &nbsp;labelText&nbsp; --> "

// 条件边（虚线）
" -.-> "

// 有标签的条件边
" -. &nbsp;labelText&nbsp; .-> "
```

若标签超过 `wrapLabelNWords` 个词，使用 `&nbsp;<br>&nbsp;` 进行换行。

#### 5. 添加样式定义

```
classDef default fill:#f2f0ff,line-height:1.2;
classDef first fill-opacity:0;
classDef last fill:#bfb6fc;
```

### 完整示例输出

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
graph TD;
	__start__([<p>__start__</p>]):::first
	ChatOpenAI(ChatOpenAI)
	StrOutputParser(StrOutputParser)
	__end__([<p>__end__</p>]):::last
	__start__ --> ChatOpenAI;
	ChatOpenAI --> StrOutputParser;
	StrOutputParser --> __end__;
	classDef default fill:#f2f0ff,line-height:1.2;
	classDef first fill-opacity:0;
	classDef last fill:#bfb6fc;
```

---

## `drawMermaidImage` 函数

```typescript
export async function drawMermaidImage(
  mermaidSyntax: string,
  config?: {
    imageType?: "png" | "jpeg" | "webp";
    backgroundColor?: string;
  }
): Promise<Blob>
```

通过 `mermaid.ink` 在线 API 将 Mermaid 语法渲染为图片。

### 工作原理

1. 将 Mermaid 语法编码为 Base64Url 格式（调用 `toBase64Url`）
2. 处理背景颜色：
   - 十六进制颜色（`#RRGGBB`）直接传递
   - 非十六进制颜色名称（如 `"white"`）添加 `!` 前缀（mermaid.ink 的约定）
3. 构造 URL：`https://mermaid.ink/img/{encoded}?bgColor={bg}&type={imageType}`
4. 使用 `fetch` 获取图片内容并返回 `Blob`

### 注意事项

- 依赖外部网络服务（`mermaid.ink`），在离线环境或网络受限环境中无法使用
- `fetch` API 在 Node.js 18+ 中原生可用，旧版本需要 polyfill
- 返回的 `Blob` 可直接写入文件（Node.js）或通过 URL.createObjectURL 在浏览器中显示

### 使用示例

```typescript
const chain = prompt.pipe(llm).pipe(outputParser);
const graph = chain.getGraph();

// 获取 Mermaid 语法字符串
const mermaidSyntax = graph.drawMermaid();
console.log(mermaidSyntax);

// 获取 PNG 图片
const imageBlob = await graph.drawMermaidPng({ backgroundColor: "white" });
const buffer = await imageBlob.arrayBuffer();
fs.writeFileSync("chain_graph.png", Buffer.from(buffer));
```

---

## Markdown 特殊字符处理

```typescript
const MARKDOWN_SPECIAL_CHARS = ["*", "_", "`"];
```

这些字符在 Mermaid 的节点标签中会被解释为 Markdown 格式（加粗、斜体、代码）。当节点名称以这些字符开头或结尾时，会用 `<p>` 标签包裹以保持原始字面含义：

```
输入: "*nodeLabel*"
输出: "<p>*nodeLabel*</p>"  →  Mermaid 不会将其解析为加粗
```
