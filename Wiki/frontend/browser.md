---
title: 浏览器原理
aliases:
  - Browser
  - 浏览器
  - 渲染流程
  - Cookie
  - 关键渲染路径
status: draft
source: [[../raw/Front-end/Browser.md]]
tags:
  - domain/frontend
  - concept/browser
---

## 核心内容

### Cookie 属性
| 属性 | 说明 |
|------|------|
| `Domain` | 可接收 Cookie 的域名范围（SSO 设主域名） |
| `Path` | 限定 URL 路径，默认 `/` |
| `Expires` / `Max-Age` | GMT 绝对时间 / 秒数相对时间 |
| `Secure` | 仅 HTTPS 传输 |
| `HttpOnly` | 禁止 JS `document.cookie` 访问 |
| `SameSite` | Strict（完全禁第三方）/ Lax（顶级导航允）/ None |

### 关键渲染路径（7 阶段）
| 阶段 | 线程 | 产物 |
|------|------|------|
| 1. 解析 HTML | 主线程 | DOM 树 + CSSOM 树 |
| 2. 样式计算 | 主线程 | Computed Style |
| 3. 布局 | 主线程 | 布局树（含几何信息，`display:none` 被排除） |
| 4. 分层 | 主线程 | 图层树（`z-index`/`will-change` 触发独立图层） |
| 5. 绘制 | 主线程 | 每个图层的绘制指令集 |
| 6. 分块 | 合成线程 | 图层切割为小块 |
| 7. 光栅化 | 光栅化线程池 | 位图数据 → GPU 合成显示 |

### 解析阻塞
- **CSS**（link）：预解析线程并行下载，不阻塞 DOM 解析，但**阻塞渲染**
- **JS**（script）：主线程同步执行，**阻塞 DOM 解析**（因为 JS 可能修改 DOM）

### 性能优化暗示
- `will-change: transform` → 提前创建独立图层（避免重绘影响整个页面）
- 减少重排（layout）和重绘（paint）是前端性能的核心

## 引用来源
- [[../raw/Front-end/Browser.md]]

## 关联笔记
- [[frontend/html-css]] — 层叠上下文与分层渲染的关系
- [[frontend/vite]] — `assetsInlineLimit` 影响资源加载策略
- [[base/network]] — 浏览器缓存（强/协商缓存）与 HTTP 请求

## 待补充/疑问
- 回流（reflow）和重绘（repaint）的触发条件与优化
- 事件循环（Event Loop）和微任务/宏任务
- V8 垃圾回收机制
- 源素材文件极大（132K tokens），仅读取了前 60 行，大量内容待后续处理
