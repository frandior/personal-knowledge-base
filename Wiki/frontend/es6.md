---
title: ES6+ 核心特性
aliases:
  - ES6
  - 防抖
  - 节流
  - 柯里化
  - WebSocket
  - SSE
  - Set
  - reduce
status: draft
source:
  - [[../raw/Front-end/ES6.md]]
  - [[../raw/Front-end/JS Fun.md]]
tags:
  - domain/frontend
  - concept/es6
---

## 核心内容

### 数组操作
| 方法 | 用途 | 示例 |
|------|------|------|
| `Set` 去重 | 利用 Set 唯一性 | `[...new Set([1,2,2,3])]` → `[1,2,3]` |
| `reduce(cb, init)` | 累加/聚合 | `arr.reduce((prev, cur) => prev + cur, 0)` |
| `flat(depth)` | 扁平化嵌套数组 | `[1,[2,[3]]].flat(2)` → `[1,2,3]` |
| `flatMap(cb)` | map + flat(1) | `[2,3,4].flatMap(x => [x, x*2])` |

### 防抖与节流
| 策略 | 行为 | 适用场景 |
|------|------|---------|
| **防抖** | n 秒内重复触发则重新计时 | 搜索框输入、窗口 resize |
| **节流** | 单位时间内只执行一次 | 滚动加载、按钮提交 |

```javascript
// 防抖：延迟执行，重复触发则重置
function debounce(fn, wait) {
  let timer = null;
  return () => {
    clearTimeout(timer);
    timer = setTimeout(fn, wait);
  };
}
// 节流：固定间隔执行
function throttle(fn, gapTime) {
  let last = 0;
  return () => {
    const now = Date.now();
    if (now - last > gapTime) { fn(); last = now; }
  };
}
```

### 函数柯里化
将多参数函数转为嵌套单参数函数：
```javascript
const curry = (fn) => {
  const generator = (...args) =>
    fn.length === args.length ? fn(...args) : (...args2) => generator(...args, ...args2);
  return generator;
};
curriedAdd(1)(2)(3)(4); // 所有参数到齐才执行
```

### WebSocket 封装要点
- 自动重连（`reconnectInterval` + `maxReconnectAttempts`）
- 心跳检测（定时 ping，收到消息重置）
- 消息队列（连接未就绪时缓存、连接后 flush）
- 事件总线（`on/off/dispatchEvent` 模式）

### SSE（Server-Sent Events）
- 服务端单向推送，基于 HTTP
- 使用 `EventSource` 或 `EventSourcePolyfill`（支持自定义 header）
- 自动重连机制内置于协议

### UMD 规范
依次检测 AMD → CommonJS → 全局变量，适配多种模块系统。

## 引用来源
- [[../raw/Front-end/ES6.md]]
- [[../raw/Front-end/JS Fun.md]]

## 关联笔记
- [[frontend/vue3]] — `customRef` 防抖、Pinia 持久化
- [[frontend/typescript]] — 泛型 + `computed` 缓存工厂函数

## 待补充/疑问
- Promise/async-await 详细用法
- ES6+ 模块化（import/export）详解
- 圈复杂度（Cyclomatic Complexity）ESLint 配置
