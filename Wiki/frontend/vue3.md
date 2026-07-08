---
title: Vue3 组合式 API
aliases:
  - Vue3
  - Composition API
  - 组合式 API
  - ref
  - reactive
  - v-model
  - Pinia
  - defineModel
  - Teleport
  - Suspense
status: ready
source: [[../raw/Front-end/Vue3.md]]
tags:
  - domain/frontend
  - concept/vue3
---

## 核心内容

### 响应式核心
| API | 用途 | 注意 |
|-----|------|------|
| `ref<T>(value)` | 包装基本类型/对象为响应式 | `.value` 访问，模板自动解包 |
| `reactive<T>(obj)` | 包装对象为深度响应式 | 不可整体替换，用 `Object.assign` |
| `toRef(obj, 'key')` | 解构单个响应式属性 | 保持与源对象的响应式链接 |
| `toRefs(obj)` | 解构全部属性为 ref | 模板中直接使用，无需 `.value` |
| `computed(() => expr)` | 计算属性（缓存） | 默认只读，提供 get/set 可写 |
| `watch(source, cb, opts)` | 监听响应式变化 | `{ immediate: true }` 立即执行 |
| `customRef((track, trigger) => {})` | 自定义响应式（如防抖） | track 收集依赖，trigger 派发更新 |

### 组件通信
| 方式 | API | 场景 |
|------|-----|------|
| 父→子 | `defineProps<T>()` + `withDefaults` | 单向数据流 |
| 子→父 | `defineEmits(['event'])` | 事件回调 |
| 双向绑定 | `defineModel<T>('name')` (3.4+) | 替代 props + emit 的 v-model 写法 |
| 兄弟/跨层级 | mitt / vue3-eventbus | 简单场景的事件总线 |
| 祖→孙 | `provide('key', val)` + `inject('key')` | 深层透传，避免 prop drilling |

### v-model 演进
```typescript
// 3.4+ 推荐写法（defineModel 编译器宏）
const title = defineModel('title');
const [content, modifiers] = defineModel('content', {
  type: String,
  get(value) { return modifiers.trim ? value.trim() : value; }
});

// 传统写法（兼容旧版本）
const props = defineProps<{ modelValue: string }>();
const emit = defineEmits(['update:modelValue']);
```

### 高级特性速览
| 特性 | 用途 | 版本 |
|------|------|:--:|
| `<Teleport to="body">` | 将 DOM 渲染到指定位置 | 3.0 |
| `<Suspense>` + `#fallback` | 异步组件统一加载状态 | 3.0 |
| `defineAsyncComponent` | 异步加载组件 + loading/error 状态 | 3.0 |
| `<component :is="comp">` | 动态组件切换 | 3.0 |
| `useTemplateRef('name')` | 模板引用（替代 ref 函数方式） | 3.5 |
| `defineOptions({ name })` | 定义组件选项（无需额外 script） | 3.3 |
| `useAttrs()` | 获取未被 props 接收的属性 | 3.0 |

### 全局挂载
```typescript
// 插件方式（推荐）
export const globalPlugin = {
  install(app: App) {
    app.config.globalProperties.$baseURL = '/api';
  }
};
// TS 声明合并
declare module '@vue/runtime-core' {
  interface ComponentCustomProperties {
    $baseURL: string;
  }
}
```

### Pinia 状态管理
| 概念 | Vuex 对比 | Pinia 特点 |
|------|----------|-----------|
| store | modules（嵌套） | 扁平 `defineStore('id', options)` |
| state | state | 直接修改，无需 mutation |
| getters | getters | 同 computed |
| actions | actions + mutations | 合并为 actions（支持 async） |
| TS | 弱 | 完整类型推导 |
| 持久化 | 需插件 | `pinia-plugin-persist` 插件配置 `persist.enabled: true` |

## 引用来源
- [[../raw/Front-end/Vue3.md]]

## 关联笔记
- [[frontend/typescript]] — `PropType` / `ExtractPropTypes` / `ComponentInternalInstance` 类型
- [[frontend/vite]] — `AutoImport` 自动导入 Vue API，`vite-plugin-checker` TS 检查
- [[base/network]] — Proxy/Reflect 是 Vue3 响应式的底层机制

## 待补充/疑问
- Pinia 可拆分为独立原子笔记（store 结构、插件生态）
- `customRef` 的防抖实现可独立成代码示例页
- `Proxy` vs `Object.defineProperty` 对比（Vue3 vs Vue2 响应式差异）
- 源素材中的 JS OOP（class/extends/super/static）归入后续 ES6 页面
