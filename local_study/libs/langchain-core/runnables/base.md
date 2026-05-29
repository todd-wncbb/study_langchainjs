# base.ts — Runnable 核心实现（重点文件）

**文件路径**: `libs/langchain-core/src/runnables/base.ts`

## 概述

这是整个 Runnables 系统最重要的文件，定义了 LangChain Expression Language（LCEL）的核心抽象。文件包含：
- `Runnable` 抽象基类（所有可运行单元的基础）
- 所有内置 Runnable 实现（序列、并行、Lambda、绑定等）
- `pipe()` 操作符的实现
- 流式处理在链中的传播机制
- `streamLog` 和 `streamEvents` 的实现

---

## LCEL（LangChain Expression Language）简介

LCEL 是 LangChain 的声明式链式组合语法。核心思想是：**任何 Runnable 都可以通过 `pipe()` 与另一个 Runnable 组合，形成新的 Runnable**。

```typescript
// LCEL 示例
const chain = prompt.pipe(llm).pipe(outputParser);
// 等价于：
const chain = RunnableSequence.from([prompt, llm, outputParser]);
```

组合后的链本身也是 `Runnable`，具备完整的 `invoke`、`batch`、`stream`、`streamEvents` 能力。

---

## 辅助类型

### `RunnableFunc<RunInput, RunOutput, CallOptions>`

```typescript
export type RunnableFunc<RunInput, RunOutput, CallOptions> = (
  input: RunInput,
  options: CallOptions | Record<string, any>
) => RunOutput | Promise<RunOutput>;
```

可被 `_coerceToRunnable` 转换为 `RunnableLambda` 的函数类型。

### `RunnableLike<RunInput, RunOutput>`

```typescript
export type RunnableLike<RunInput, RunOutput> =
  | RunnableInterface<RunInput, RunOutput>  // 已有 Runnable 实例
  | RunnableFunc<RunInput, RunOutput>        // 普通函数
  | RunnableMapLike<RunInput, RunOutput>;    // 键值对对象（自动变为 RunnableMap）
```

`pipe()` 方法接受的参数类型，通过 `_coerceToRunnable` 自动转换。

---

## 辅助函数

### `_coerceToDict`

```typescript
export function _coerceToDict(value: any, defaultKey: string)
```

将非对象值包装为对象（`{ [defaultKey]: value }`），用于将各种类型的输入/输出统一格式化后提交给回调系统（如 `handleChainStart(input)`）。

### `_coerceToRunnable`

```typescript
export function _coerceToRunnable<RunInput, RunOutput>(
  coerceable: RunnableLike<RunInput, RunOutput>
): Runnable<RunInput, RunOutput>
```

将各种类型转换为 `Runnable`：
- 函数 → `RunnableLambda`
- `RunnableInterface` 实例 → 直接返回
- 非数组对象（键值对） → `RunnableMap`（所有值递归转换）

这是 `pipe()` 能接受函数和普通对象的底层机制。

---

## `Runnable` 抽象基类

```typescript
export abstract class Runnable<RunInput, RunOutput, CallOptions extends RunnableConfig>
  extends Serializable
  implements RunnableInterface<RunInput, RunOutput, CallOptions>
```

### 核心属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `lc_runnable` | `true` | 标记此对象为 Runnable（用于 `isRunnableInterface` 检测） |
| `name?` | `string` | 可选的自定义名称 |

### 抽象方法

```typescript
abstract invoke(input: RunInput, options?: Partial<CallOptions>): Promise<RunOutput>;
```

子类**必须实现**此方法，是最基本的单次执行入口。

---

### `batch` 方法

```typescript
async batch(inputs: RunInput[], options?, batchOptions?): Promise<(RunOutput | Error)[]>
```

默认实现：使用 `AsyncCaller` 控制并发，对每个输入调用 `invoke`。

`AsyncCaller` 从 `config.maxConcurrency` 或 `batchOptions.maxConcurrency` 获取并发限制。若 `returnExceptions: true`，单个失败会被捕获为 `Error` 对象而非抛出。

子类（如 `RunnableSequence`）可覆盖此方法以提供更高效的批量处理。

---

### `_streamIterator` 方法

```typescript
async *_streamIterator(input: RunInput, options?): AsyncGenerator<RunOutput>
```

**流式输出的核心生成器**。默认实现仅调用 `invoke` 并 `yield` 结果（无真实流式效果）。

子类（如 `RunnableLambda`、`RunnableMap`）应覆盖此方法以实现真正的流式输出。

---

### `stream` 方法

```typescript
async stream(input: RunInput, options?): Promise<IterableReadableStream<RunOutput>>
```

包装 `_streamIterator`，返回一个 `IterableReadableStream`（同时实现 `ReadableStream` 和 `AsyncIterable`）。

关键细节：使用 `AsyncGeneratorWithSetup` 缓冲第一个 chunk，让初始错误能够立即浮出（而非等到消费者开始读取流时才报错）。

---

### `transform` 方法

```typescript
async *transform(
  generator: AsyncGenerator<RunInput>,
  options: Partial<CallOptions>
): AsyncGenerator<RunOutput>
```

**流式链传播的关键方法**。

默认实现：缓冲输入流的所有 chunk，合并后调用 `_streamIterator`。这意味着默认实现**不支持真正的流式输入**，只有显式实现 `transform` 的子类（如 `RunnableMap`、`RunnableAssign`）才能在输入完整到达前就开始输出。

---

### `_transformStreamWithConfig` 方法

```typescript
protected async *_transformStreamWithConfig<I, O>(
  inputGenerator: AsyncGenerator<I>,
  transformer: (generator, runManager?, options?) => AsyncGenerator<O>,
  options?
): AsyncGenerator<O>
```

**内部流式处理的脚手架方法**，处理回调集成、错误上报、日志 tapping 等横切关注点。

工作流程：
1. 获取 `CallbackManager`，启动 `handleChainStart`（延迟输入，因为输入是流式的）
2. 注入 `EventStreamCallbackHandler` 和 `LogStreamCallbackHandler` 的 tap（用于 `streamEvents` 和 `streamLog`）
3. 消费 `transformer` 生成器，yield 每个 chunk，同时累积最终输出
4. 调用 `handleChainEnd` 或 `handleChainError`

子类在实现流式处理时应调用此方法：
```typescript
transform(generator, options) {
  return this._transformStreamWithConfig(
    generator,
    this._transform.bind(this),
    options
  );
}
```

---

### `pipe` 操作符

```typescript
pipe<NewRunOutput>(
  coerceable: RunnableLike<RunOutput, NewRunOutput>
): Runnable<RunInput, Exclude<NewRunOutput, Error>>
```

**LCEL 的核心操作符**，将当前 Runnable 与下一个 Runnable 组合为 `RunnableSequence`。

`Exclude<NewRunOutput, Error>` 是 TypeScript 类型体操，告诉类型系统组合后的链不会返回 `Error`（错误通过异常抛出，而非作为返回值）。

```typescript
// 链式调用，每次 pipe 返回新的 RunnableSequence
const chain = a.pipe(b).pipe(c);
// 等价于：RunnableSequence({ first: a, middle: [b], last: c })
// 注意：RunnableSequence.pipe() 会优化，避免嵌套序列
```

---

### `pick` 和 `assign` 便捷方法

```typescript
pick(keys: string | string[]): Runnable
assign(mapping: RunnableMapLike<Record<string, unknown>, Record<string, unknown>>): Runnable
```

- `pick`：自动附加一个 `RunnablePick` 步骤，从字典输出中选取指定键
- `assign`：自动附加一个 `RunnableAssign` 步骤，向字典输出中添加新键值对

---

### `streamLog` 方法（已废弃）

```typescript
async *streamLog(
  input: RunInput,
  options?,
  streamOptions?: Omit<LogStreamCallbackHandlerInput, "autoClose">
): AsyncGenerator<RunLogPatch>
```

**已废弃**，推荐使用 `.stream()` 代替。

通过 `LogStreamCallbackHandler` 捕获所有子运行的日志，以 JSON Patch 格式流式输出状态变更。每个 `RunLogPatch` 包含一组 `ops`（JSON Patch 操作），消费者可将其应用到初始状态对象上，重建完整的运行日志。

工作原理：
1. 将 `LogStreamCallbackHandler` 注入 `config.callbacks`
2. 同时运行 `this.stream()` 消费实际输出
3. 将输出 chunks 作为 `add` 操作写入 `logStreamCallbackHandler.writer`
4. yield 回调 handler 产生的 `RunLogPatch` 事件

---

### `streamEvents` 方法

```typescript
streamEvents(
  input: RunInput,
  options: Partial<CallOptions> & { version: "v1" | "v2" },
  streamOptions?
): IterableReadableStream<StreamEvent | Uint8Array>
```

生成详细的运行事件流，提供比 `streamLog` 更丰富的实时进度信息。

支持两个版本：
- **v1**（已废弃）：基于 `streamLog` 实现，将日志 patch 转换为 StreamEvent 格式
- **v2**（推荐）：基于 `EventStreamCallbackHandler` 直接捕获事件

支持 `encoding: "text/event-stream"` 选项，将事件转换为 HTTP SSE 格式（`Uint8Array`）。

---

### `streamLog` vs `streamEvents` 的区别

| 特性 | `streamLog` | `streamEvents` |
|------|-------------|----------------|
| 状态 | 已废弃 | 推荐使用（v2） |
| 输出格式 | `RunLogPatch`（JSON Patch） | `StreamEvent`（结构化事件对象） |
| 数据模型 | 增量状态更新，消费者需累积重建 | 离散事件，每个事件完整自包含 |
| 自定义事件 | 不支持 | v2 支持 `dispatchCustomEvent` |
| 实现机制 | `LogStreamCallbackHandler` | `EventStreamCallbackHandler` |
| 内部运行可见性 | 高（完整的 logs 字典） | 高（但以事件形式） |
| SSE 编码 | 不支持 | 支持 `encoding: "text/event-stream"` |

**StreamEvent 结构**：
```typescript
{
  event: "on_chain_start" | "on_chain_stream" | "on_chain_end" | ...,
  name: string,           // Runnable 名称
  run_id: string,         // 此次运行的唯一 ID
  tags: string[],
  metadata: Record<string, any>,
  data: {
    input?: any,    // start 事件包含
    output?: any,   // end 事件包含
    chunk?: any,    // stream 事件包含
  }
}
```

---

### `withRetry`、`withConfig`、`withFallbacks`、`withListeners` 装饰方法

这些方法返回新的 Runnable 包装器：

| 方法 | 返回类型 | 作用 |
|------|----------|------|
| `withRetry(fields)` | `RunnableRetry` | 添加重试逻辑 |
| `withConfig(config)` | `RunnableBinding` | 绑定固定配置 |
| `withFallbacks(fallbacks)` | `RunnableWithFallbacks` | 添加备用 Runnable |
| `withListeners({onStart, onEnd, onError})` | `RunnableBinding` | 绑定生命周期监听器 |

### `asTool` 方法

```typescript
asTool<T extends RunInput = RunInput>(fields: {
  name?: string;
  description?: string;
  schema: InteropZodType<T>;
}): RunnableToolLike<InteropZodType<T | ToolCall>, RunOutput>
```

将任意 Runnable 转换为可被 LLM 调用的工具（Tool），内部调用 `convertRunnableToTool`。

---

## `RunnableBinding<RunInput, RunOutput, CallOptions>`

```typescript
export class RunnableBinding<...> extends Runnable<...>
```

**包装器模式**：将一个 Runnable 与一部分配置绑定，调用时合并绑定配置与运行时配置。

### 核心字段

```typescript
bound: Runnable<RunInput, RunOutput, CallOptions>;  // 被包装的 Runnable
config: RunnableConfig;                              // 绑定的固定配置
kwargs?: Partial<CallOptions>;                       // 额外的调用选项（已废弃）
configFactories?: Array<(config) => RunnableConfig | Promise<RunnableConfig>>;
```

### `_mergeConfig` 方法

```typescript
async _mergeConfig(...options): Promise<Partial<CallOptions>>
```

合并绑定配置、运行时配置，以及所有 `configFactories`（动态配置工厂，`withListeners` 使用此机制）的输出。

### 所有方法均代理给 `this.bound`

`invoke`、`batch`、`stream`、`transform`、`streamEvents` 都先调用 `_mergeConfig` 合并配置，再转发给 `this.bound` 执行。

**示例**：
```typescript
const runnable = RunnableLambda.from(enhanceProfile);
const adminRunnable = runnable.withConfig({ configurable: { role: "Admin" } });
// adminRunnable 是 RunnableBinding，每次调用时自动注入 role: "Admin"
```

---

## `RunnableEach<RunInputItem, RunOutputItem, CallOptions>`

```typescript
export class RunnableEach<RunInputItem, RunOutputItem, CallOptions>
  extends Runnable<RunInputItem[], RunOutputItem[], CallOptions>
```

将数组输入中的每个元素分别交给 `bound` Runnable 处理，本质上是调用 `this.bound.batch(inputs, config)`。

**示例**：
```typescript
const chain = new RunnableEach({
  bound: upperCaseLambda.pipe(greetingLambda),
});
await chain.invoke(["alice", "bob", "carol"]);
// ["Hello, ALICE!", "Hello, BOB!", "Hello, CAROL!"]
```

---

## `RunnableRetry<RunInput, RunOutput, CallOptions>`

```typescript
export class RunnableRetry<...> extends RunnableBinding<...>
```

继承自 `RunnableBinding`，在失败时自动重试。

### 核心参数

```typescript
protected maxAttemptNumber = 3;  // 最大尝试次数（含首次）
onFailedAttempt: (error, input) => any;  // 每次失败时的回调
```

### 实现细节

使用 `pRetry` 库实现指数退避重试（`randomize: true` 添加随机抖动）：

```typescript
// invoke 内部
await pRetry(
  (attemptNumber) => super.invoke(input, this._patchConfigForRetry(attemptNumber, config)),
  {
    onFailedAttempt: ({ error }) => this.onFailedAttempt(error, input),
    retries: Math.max(this.maxAttemptNumber - 1, 0),  // pRetry 的 retries 是额外重试次数
    randomize: true,
  }
);
```

每次重试时会添加 `retry:attempt:N` 标签（通过 `_patchConfigForRetry`），便于追踪区分不同尝试。

批量重试（`_batch`）更智能：维护 `resultsMap`，只对失败的输入重试，成功的输入结果被缓存。

---

## `RunnableSequence<RunInput, RunOutput>`

```typescript
export class RunnableSequence<RunInput, RunOutput> extends Runnable<RunInput, RunOutput>
```

**LCEL 链的核心数据结构**，将多个 Runnable 串联执行。

### 结构

```typescript
protected first: Runnable<RunInput>;    // 第一个步骤
protected middle: Runnable[] = [];      // 中间步骤（任意数量）
protected last: Runnable<any, RunOutput>; // 最后一个步骤
```

这个三分结构是为了 TypeScript 类型推导：`first` 约束了输入类型，`last` 约束了输出类型，`middle` 不约束中间类型。

### `steps` getter

```typescript
get steps() { return [this.first, ...this.middle, this.last]; }
```

### `invoke` 实现

```typescript
async invoke(input, options) {
  // 启动整体 chain 的回调追踪
  const runManager = await callbackManager?.handleChainStart(...);
  let nextStepInput = input;
  for (const step of [this.first, ...this.middle]) {
    nextStepInput = await step.invoke(
      nextStepInput,
      patchConfig(config, { callbacks: runManager?.getChild(`seq:step:${i+1}`) })
    );
  }
  finalOutput = await this.last.invoke(nextStepInput, patchConfig(...));
  await runManager?.handleChainEnd(...);
  return finalOutput;
}
```

每个步骤使用 `runManager.getChild()` 创建子回调管理器，并带上 `seq:step:N` 标签，在 LangSmith 中形成层级追踪树。

### `_streamIterator` 流式实现

**流式链传播的精妙之处**：

```typescript
async *_streamIterator(input, options) {
  // 1. 将初始输入包装为单元素生成器
  async function* inputGenerator() { yield input; }
  
  // 2. 通过 transform 链式传播流
  let finalGenerator = steps[0].transform(inputGenerator(), config);
  for (let i = 1; i < steps.length; i++) {
    finalGenerator = await steps[i].transform(finalGenerator, config);
  }
  
  // 3. 消费最终生成器，yield 每个 chunk
  for await (const chunk of finalGenerator) {
    yield chunk;
  }
}
```

**流式传播原理**：
- 每个步骤的 `transform` 接收上一步的输出生成器作为输入
- 支持流式处理的步骤（如 `RunnableLambda`、`RunnableMap`）可以在输入未完全到达时就开始输出
- 不支持流式处理的步骤（默认 `transform` 实现）会缓冲完整输入后才处理
- 最终效果：只有**整条链中每个步骤都支持流式**时，才能实现真正的端到端流式

```
inputGenerator()
    ↓ transform (step1)
生成器1  ← step1 的 transform 消费输入，逐块输出
    ↓ transform (step2)
生成器2  ← step2 的 transform 消费生成器1，逐块输出
    ↓ ...
最终生成器 → yield chunks 给调用者
```

### `pipe` 方法优化

```typescript
pipe(coerceable) {
  if (RunnableSequence.isRunnableSequence(coerceable)) {
    // 将两个序列平展合并，避免嵌套
    return new RunnableSequence({
      first: this.first,
      middle: [...this.middle, this.last, coerceable.first, ...coerceable.middle],
      last: coerceable.last,
    });
  }
  // ...
}
```

当 `pipe` 的参数是另一个 `RunnableSequence` 时，会将其展开合并，保持序列扁平化。

### `from` 静态工厂方法

```typescript
static from([first, ...runnables], nameOrFields?) {
  return new RunnableSequence({
    first: _coerceToRunnable(first),
    middle: runnables.slice(0, -1).map(_coerceToRunnable),
    last: _coerceToRunnable(runnables[runnables.length - 1]),
  });
}
```

支持将函数、对象自动强制转换为 Runnable。

---

## `RunnableMap<RunInput, RunOutput>` / `RunnableParallel<RunInput>`

```typescript
export class RunnableMap<RunInput, RunOutput extends Record<string, any>>
  extends Runnable<RunInput, RunOutput>

export class RunnableParallel<RunInput> extends RunnableMap<RunInput> {}
```

**并行执行**：将相同的输入同时发送给多个 Runnable，收集其输出为字典。

`RunnableParallel` 是 `RunnableMap` 的别名，语义上更清晰。

### `invoke` 实现

使用 `Promise.all()` 并发执行所有步骤：
```typescript
const promises = Object.entries(this.steps).map(([key, runnable]) =>
  runnable.invoke(input, patchConfig(config, { callbacks: runManager?.getChild(`map:key:${key}`) }))
    .then(result => { output[key] = result; })
);
await raceWithSignal(Promise.all(promises), config.signal);
```

### `_transform` 流式实现

这是 `RunnableMap` 最复杂的部分，实现了**并行流式输出**：

```typescript
async *_transform(generator, runManager?, options?) {
  // 1. 将输入流复制为 N 份（每个步骤一份）
  const inputCopies = atee(generator, Object.keys(steps).length);
  
  // 2. 为每个步骤启动 transform，获取各自的输出生成器
  const tasks = new Map(
    Object.entries(steps).map(([key, runnable], i) => {
      const gen = runnable.transform(inputCopies[i], ...);
      return [key, gen.next().then(result => ({ key, gen, result }))];
    })
  );
  
  // 3. 竞争式消费：谁先有输出就先 yield
  while (tasks.size) {
    const { key, result, gen } = await Promise.race(tasks.values());
    tasks.delete(key);
    if (!result.done) {
      yield { [key]: result.value };  // 部分输出
      tasks.set(key, gen.next().then(...));
    }
  }
}
```

输出的每个 chunk 可能只包含部分键，消费者需要合并这些 chunks 才能得到完整的字典。

---

## `RunnableTraceable<RunInput, RunOutput>`

```typescript
export class RunnableTraceable<RunInput, RunOutput> extends Runnable<RunInput, RunOutput>
```

包装 LangSmith `traceable` 装饰函数，使其能作为 Runnable 在链中使用。

**注意**：构造 `RunnableLambda` 时，如果传入的是 `traceable` 包装的函数，会自动构造为 `RunnableTraceable`（在 `RunnableLambda` 构造函数中检测并重定向）。

---

## `RunnableLambda<RunInput, RunOutput, CallOptions>`

```typescript
export class RunnableLambda<RunInput, RunOutput, CallOptions>
  extends Runnable<RunInput, RunOutput, CallOptions>
```

**最灵活的 Runnable**，将任意函数包装为 Runnable。

### 构造函数的特殊行为

若传入的函数是 `traceable` 包装的，**构造函数会返回 `RunnableTraceable`**（通过非标准的 `return` 语句）：
```typescript
constructor(fields: { func: ... }) {
  if (isTraceableFunction(fields.func)) {
    return RunnableTraceable.from(fields.func) as unknown as RunnableLambda<...>;
  }
  // ...
}
```

### `_invoke` 方法

```typescript
async _invoke(input, config?, runManager?) {
  return new Promise((resolve, reject) => {
    AsyncLocalStorageProviderSingleton.runWithConfig(
      pickRunnableConfigKeys(childConfig),
      async () => {
        let output = await this.func(input, { ...childConfig });
        
        // 处理返回值为 Runnable 的情况（动态路由）
        if (output && Runnable.isRunnable(output)) {
          output = await output.invoke(input, { ...childConfig });
        }
        
        // 处理返回值为异步迭代器的情况（生成器函数）
        else if (isAsyncIterable(output)) {
          // 消费并合并所有 chunks
          for await (const chunk of consumeAsyncIterableInContext(childConfig, output)) {
            finalOutput = this._concatOutputChunks(finalOutput, chunk);
          }
          output = finalOutput;
        }
        
        // 处理同步迭代器
        else if (isIterableIterator(output)) { ... }
        
        resolve(output);
      }
    );
  });
}
```

支持的函数返回值类型：
1. **普通值或 Promise**：直接作为输出
2. **Runnable**：用当前输入再次调用该 Runnable（动态路由，递归深度受 `recursionLimit` 控制）
3. **AsyncIterable / AsyncGenerator**：消费并合并所有 chunks
4. **IterableIterator**（同步生成器）：消费并合并所有 chunks

### `_transform` 流式实现

```typescript
async *_transform(generator, runManager?, config?) {
  // 缓冲输入
  let finalChunk;
  for await (const chunk of generator) {
    finalChunk = this._concatOutputChunks(finalChunk, chunk);
  }
  
  // 执行函数并处理各种输出类型（与 _invoke 类似）
  const output = await this.func(finalChunk, { ...childConfig });
  
  if (Runnable.isRunnable(output)) {
    // 委托给内部 Runnable 的流式输出
    const stream = await output.stream(finalChunk, childConfig);
    for await (const chunk of stream) { yield chunk; }
  } else if (isAsyncIterable(output)) {
    for await (const chunk of consumeAsyncIterableInContext(childConfig, output)) {
      yield chunk;
    }
  } else if (isIterableIterator(output)) {
    for (const chunk of consumeIteratorInContext(childConfig, output)) {
      yield chunk;
    }
  } else {
    yield output;
  }
}
```

注意：`_transform` 中依然需要先缓冲完整输入（因为用户函数接收完整输入）。但输出如果是生成器或 Runnable，则可以流式输出。

---

## `RunnableWithFallbacks<RunInput, RunOutput>`

```typescript
export class RunnableWithFallbacks<RunInput, RunOutput>
  extends Runnable<RunInput, RunOutput>
```

**回退机制**：尝试主 Runnable，失败后依次尝试备用 Runnable。

### 实现逻辑

```typescript
*runnables() {
  yield this.runnable;           // 主 Runnable 先执行
  for (const fallback of this.fallbacks) {
    yield fallback;              // 依次尝试备用
  }
}

async invoke(input, options?) {
  let firstError;
  for (const runnable of this.runnables()) {
    try {
      return await runnable.invoke(input, childConfig);
    } catch (e) {
      firstError = firstError ?? e;
    }
  }
  throw firstError;  // 所有都失败则抛出第一个错误
}
```

### 流式回退限制

注释中明确说明：**流式回退只在创建流时失败才生效**，流已开始后的错误不会触发回退：
```typescript
async *_streamIterator(input, options?) {
  for (const runnable of this.runnables()) {
    try {
      // 仅在 stream() 调用失败时回退
      stream = await runnable.stream(input, childConfig);
      break;  // 成功创建流，不再尝试其他
    } catch (e) { ... }
  }
  // 此后直接消费流，错误不再回退
  for await (const chunk of stream) { yield chunk; }
}
```

---

## `RunnableAssign<RunInput, RunOutput>`

```typescript
export class RunnableAssign<RunInput extends Record<string, any>, RunOutput>
  extends Runnable<RunInput, RunOutput>
```

**字典扩展**：将输入字典与 `RunnableMap` 的输出合并。

```typescript
async invoke(input, options?) {
  const mapperResult = await this.mapper.invoke(input, options);
  return { ...input, ...mapperResult } as RunOutput;  // 保留原有键，加入新键
}
```

### 流式实现的巧妙之处

在流式模式下，使用 `atee` 将输入流**分叉**为两份，一份传给 mapper，另一份直接 passthrough：

```typescript
async *_transform(generator, runManager?, options?) {
  const mapperKeys = this.mapper.getStepsKeys();
  const [forPassthrough, forMapper] = atee(generator);  // 分叉输入流
  const mapperOutput = this.mapper.transform(forMapper, ...);
  const firstMapperChunkPromise = mapperOutput.next();  // 启动 mapper
  
  // 先 yield 所有非 mapper 键的输入字段
  for await (const chunk of forPassthrough) {
    const filtered = Object.fromEntries(
      Object.entries(chunk).filter(([key]) => !mapperKeys.includes(key))
    );
    if (Object.keys(filtered).length > 0) yield filtered;
  }
  
  // 再 yield mapper 的输出
  yield (await firstMapperChunkPromise).value;
  for await (const chunk of mapperOutput) { yield chunk; }
}
```

---

## `RunnablePick<RunInput, RunOutput>`

```typescript
export class RunnablePick<RunInput extends Record<string, any>, RunOutput>
  extends Runnable<RunInput, RunOutput>
```

**字典选取**：从字典输入中选取指定键。

```typescript
async _pick(input: RunInput): Promise<RunOutput> {
  if (typeof this.keys === "string") {
    return input[this.keys];  // 单键：直接返回值
  } else {
    // 多键：返回过滤后的字典（跳过 undefined 值）
    const picked = this.keys
      .map(key => [key, input[key]])
      .filter(v => v[1] !== undefined);
    return picked.length === 0 ? undefined : Object.fromEntries(picked);
  }
}
```

---

## `RunnableToolLike<RunInput, RunOutput>`

```typescript
export class RunnableToolLike<RunInput extends InteropZodType, RunOutput>
  extends RunnableBinding<InferInteropZodOutput<RunInput>, RunOutput>
```

将 Runnable 包装为可被 LLM 工具调用（Tool Calling）机制使用的 Runnable。

### 核心功能

在构造函数中自动创建一个前置序列：

```typescript
const sequence = RunnableSequence.from([
  // 步骤1：解析并验证工具调用输入
  RunnableLambda.from(async (input) => {
    if (_isToolCall(input)) {
      // 如果输入是 ToolCall 格式，解析 args 并用 schema 验证
      toolInput = await interopParseAsync(this.schema, input.args);
    }
    return toolInput;
  }).withConfig({ runName: `${fields.name}:parse_input` }),
  
  // 步骤2：实际的 bound Runnable
  fields.bound,
]).withConfig({ runName: fields.name });
```

这样工具既能直接接收结构化输入，也能接收 LLM 返回的 `ToolCall` 对象（自动解析）。

### `convertRunnableToTool` 辅助函数

```typescript
export function convertRunnableToTool<RunInput, RunOutput>(
  runnable: Runnable<RunInput, RunOutput>,
  fields: { name?, description?, schema: InteropZodType<RunInput> }
): RunnableToolLike<...>
```

处理特殊情况：若 schema 是简单的 `z.string()`，自动转换为 `z.object({ input: z.string() }).transform(x => x.input)`，确保 LLM 工具调用参数格式正确。

---

## 流式处理在链中的传播总结

```
用户调用 chain.stream(input)
    ↓
RunnableSequence._streamIterator(input)
    │
    ├─ 将 input 包装为单元素 AsyncGenerator
    │
    ├─ step[0].transform(inputGen)  ←── 返回 AsyncGenerator<O0>
    ├─ step[1].transform(gen0)      ←── 返回 AsyncGenerator<O1>
    ├─ step[2].transform(gen1)      ←── 返回 AsyncGenerator<O2>
    │
    └─ for await (chunk of finalGen)
           yield chunk              ←── 逐块输出给用户

关键：transform 是懒执行的
- gen.next() 被调用时，才会触发上游生成器
- 支持流式的步骤（如 LLM）会在生成每个 token 时立即 yield
- 不支持流式的步骤会等待完整输入才处理
```
