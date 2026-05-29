# singletons 模块总览

`singletons/` 目录管理 LangChain 核心框架中的全局单例对象，最重要的是基于 `AsyncLocalStorage` 的异步上下文传播系统。

---

## 模块一览

| 文件 | 功能 | 重要程度 |
|------|------|---------|
| [async_local_storage.md](./async_local_storage.md) | AsyncLocalStorage 提供者（runWithConfig、context 传播） | ★★★★★ |
| [async_local_storage_context.md](./async_local_storage_context.md) | 上下文变量 API（setContextVariable / getContextVariable） | ★★★★☆ |
| [async_local_storage_globals.md](./async_local_storage_globals.md) | globalThis 上的全局 ALS 实例存取 | ★★★☆☆ |
| [index.md](./index.md) | 模块入口，重导出核心单例 | ★★★☆☆ |
| [callbacks.md](./callbacks.md) | 回调执行队列（后台/前台模式） | ★★★☆☆ |
| [tracer.md](./tracer.md) | LangSmith 客户端单例 | ★★★☆☆ |

---

## AsyncLocalStorage 上下文传播原理

```
context.ts（根级）
  └→ AsyncLocalStorageProviderSingleton.initializeGlobalInstance(new AsyncLocalStorage())

Runnable.invoke(input, config)
  └→ AsyncLocalStorageProviderSingleton.runWithConfig(config, async () => {
       // 此 callback 内部所有代码（包括嵌套 await）都能看到 config
       
       // 嵌套 Runnable 也能获取到配置
       getRunnableConfig() → storage.getStore()?.extra?.[LC_CHILD_KEY]
       
       // 流式迭代时通过 AsyncGeneratorWithSetup 维持上下文
     })
```

### 关键数据结构

AsyncLocalStorage 的 `store` 是一个 `RunTree` 对象：

```typescript
RunTree {
  // LangSmith 追踪数据
  name: string,
  run_id: string,
  ...
  
  // 子 Runnable 的配置（LangChain 专用）
  extra: {
    [Symbol.for("lc:child_config")]: RunnableConfig
  },
  
  // 上下文变量（setContextVariable / getContextVariable 用）
  [Symbol.for("lc:context_variables")]: {
    [variableName]: value
  }
}
```

### 上下文变量的父子隔离

```
父 Runnable (runWithConfig → run(runTree, callback))
  ├── setContextVariable("x", "parent") → enterWith(新store{x:"parent"})
  │
  └── 子 Runnable (runWithConfig → run(新runTree, callback))
        ├── getContextVariable("x") → "parent"  （继承自父）
        ├── setContextVariable("x", "child") → enterWith(更新store{x:"child"})
        └── getContextVariable("x") → "child"   （子内部修改）
  
父 Runnable 继续:
  getContextVariable("x") → "parent"  （子修改不影响父，因为 run() 创建了新作用域）
```

---

## 循环依赖规避

`singletons/callbacks.ts` 中有一处设计取舍值得注意：

```typescript
// 直接调用 getGlobalAsyncLocalStorageInstance()
// 而不是通过 AsyncLocalStorageProviderSingleton
// 原因：避免循环依赖
const asyncLocalStorageInstance = getGlobalAsyncLocalStorageInstance();
```

`callbacks.ts` → `AsyncLocalStorageProviderSingleton` → `callbacks/manager.ts` → `callbacks.ts`，形成循环。通过直接调用底层函数绕过了中间层。

---

## 平台兼容性

| 平台 | AsyncLocalStorage 支持 | 说明 |
|------|----------------------|------|
| Node.js 16+ | 原生支持 | `node:async_hooks` |
| Deno | 原生支持 | |
| Cloudflare Workers | 原生支持 | |
| 浏览器 | 不支持 | 使用 `MockAsyncLocalStorage` |

不支持 ALS 的环境使用 `MockAsyncLocalStorage`，上下文变量功能降级为无效（但不报错）。
