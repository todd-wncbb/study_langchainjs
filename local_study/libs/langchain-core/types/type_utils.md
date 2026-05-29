# types/type-utils.ts — TypeScript 工具类型

## 概述

`types/type-utils.ts` 提供了两个通用的 TypeScript 工具类型，用于处理可选属性。

---

## 类型定义

### `Optional<T, K extends keyof T>`

```typescript
export type Optional<T, K extends keyof T> = Omit<T, K> & Partial<Pick<T, K>>;
```

将接口 `T` 中的特定键 `K` 设为可选，其余键保持不变。

**与 `Partial<T>` 的区别**：`Partial<T>` 将**所有**属性设为可选；`Optional<T, K>` 只将指定的属性设为可选。

**示例**：
```typescript
interface Config {
  host: string;
  port: number;
  timeout: number;
}

// port 和 timeout 可选，host 仍然必须
type ServerConfig = Optional<Config, "port" | "timeout">;
// 等价于：{ host: string; port?: number; timeout?: number; }
```

---

### `DeepPartial<T>`

```typescript
export type DeepPartial<T> = {
  [P in keyof T]?: T[P] extends object ? DeepPartial<T[P]> : T[P];
};
```

**深度递归**版本的 `Partial`，将对象所有嵌套层级的属性都设为可选。

**与 `Partial<T>` 的区别**：`Partial<T>` 只处理顶层属性；`DeepPartial<T>` 递归处理所有嵌套对象。

**示例**：
```typescript
interface DeepConfig {
  llm: {
    model: string;
    temperature: number;
  };
  memory: {
    maxTokens: number;
  };
}

// 所有层级属性都可选
type PartialConfig = DeepPartial<DeepConfig>;
// 等价于：
// {
//   llm?: { model?: string; temperature?: number; };
//   memory?: { maxTokens?: number; };
// }
```

---

## 与其他文件的关系

- **`runnables/config.ts`**（间接）：Runnable 配置对象使用这些工具类型处理可选配置参数。
- **各测试和集成代码**：在需要部分配置对象时使用 `DeepPartial`。
