---
title: TypeScript 类型系统
aliases:
  - TS
  - TypeScript
  - 类型体操
  - 泛型
  - Utility Types
  - 实用类型
status: draft
source: [[../raw/Front-end/TS.md]]
tags:
  - domain/frontend
  - concept/typescript
---

## 核心内容

### 基础类型速查
| 类型 | 说明 | 示例 |
|------|------|------|
| `never` | 永不返回值（抛异常/死循环），不能赋值给任何类型 | `function err(): never { throw ... }` |
| `void` | 无返回值，只能赋 `undefined` | `function fn(): void {}` |
| `tuple` | 定长+定型数组 | `[number, string]` / `[number, ...string[]]` |
| `enum` | 数字枚举有反向映射，字符串枚举无 | `enum Dir { Up, Down }` → `{0:'Up', 1:'Down', Up:0, Down:1}` |

### 类型工具速查
| 工具类型 | 作用 | 典型场景 |
|---------|------|---------|
| `Partial<T>` | 全部属性变可选 | 更新接口的部分字段 |
| `Required<T>` | 全部属性变必填 | 完整表单校验 |
| `Record<K, V>` | 构造 K→V 映射类型 | `Record<number, Employee>` |
| `Parameters<T>` | 提取函数参数类型（元组） | 获取第三方函数签名 |
| `ReturnType<T>` | 提取函数返回值类型 | 推导高阶函数返回 |
| `InstanceType<T>` | 提取构造函数实例类型 | `ref<InstanceType<typeof Modal>>()` |
| `ConstructorParameters<T>` | 提取构造函数参数类型 | 获取类构造参数类型 |
| `ExtractPropTypes<T>` | 提取 Vue props 类型 | 导出 Props 类型供外部使用 |
| `PropType<T>` | 标注复杂 prop 类型 | `Object as PropType<Book>` |

### 泛型核心模式
```typescript
// 基础泛型约束
function getProp<O extends {}, K extends keyof O>(obj: O, key: K): O[K] {
  return obj[key];
}

// 常见泛型参数命名约定
T (Type) | K/V (Key/Value) | E (Element) | R (Return) | U/V (第二/第三泛型)
```

### 类与接口
| 概念 | TypeScript 特点 |
|------|----------------|
| 访问修饰符 | `public` / `protected` / `private` + `override` |
| 抽象类 | `abstract class` 含抽象方法，子类必须实现 |
| 构造器简写 | `constructor(private name: string) {}` 自动赋值 |
| 接口继承类 | `interface Point3d extends Point {}` 包含类的成员类型 |
| 类实现接口 | `class Car implements Alarm, Light {}`（支持多实现） |

### 声明空间
| 声明类型 | 使用场景 |
|---------|---------|
| `HTMLElement` | DOM 元素类型断言（继承于 `Element`） |
| `MouseEvent` / `KeyboardEvent` | 事件类型标注（均继承 `Event`） |
| `Plugin` (from vue) | Vue 插件类型标注 |
| `namespace` | 命名空间组织枚举/接口 |
| `declare module` | 全局类型声明合并 |

## 引用来源
- [[../raw/Front-end/TS.md]]

## 关联笔记
- [[frontend/vue3]] — `PropType`/`ExtractPropTypes` 在 Vue3 中的使用，Pinia 的 TS 类型推导
- [[frontend/vite]] — `vite-env.d.ts` 声明合并，`vite-plugin-checker` TS 编译检查
- [[java/java-oop]] — Java 与 TS 的面向对象对比（修饰符/抽象类/接口/泛型）

## 待补充/疑问
- 条件类型（`extends ? :`）、模板字面量类型、映射类型（`in keyof`）等进阶类型体操
- `infer` 关键字和类型推断
- TS 编译配置 `tsconfig.json` 详解
