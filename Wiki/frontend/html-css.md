---
title: HTML & CSS
aliases:
  - HTML
  - CSS
  - Grid
  - Canvas
  - SVG
  - 层叠上下文
  - 响应式图片
status: draft
source: [[../raw/Front-end/HTML&CSS.md]]
tags:
  - domain/frontend
  - concept/html-css
---

## 核心内容

### HTML 关键技巧
| 特性 | 要点 |
|------|------|
| `content: attr(self)` | CSS 读取 HTML 自定义属性值 |
| `srcset` + `sizes` | 响应式图片：按屏幕宽度加载不同分辨率 |
| `DocumentFragment` | 批量插入 DOM 的容器，不产生额外节点 |
| 语义化标签 | `<header>` `<footer>` `<article>` 替代纯 div |

### CSS 关键技巧
| 技巧 | 说明 |
|------|------|
| `clamp(min, preferred, max)` | 响应式尺寸一步到位 |
| `padding-left: calc(100vw - 100%)` | 解决滚动条出现时的页面抖动 |
| `outline` vs `border` | outline 不占空间、绘制于元素周围 |
| `:has(+ h2)` | 相对选择器 — 选择后面紧邻 h2 的 h1 |
| `:is(ol, ul, menu)` | 参数选择器 — 多选择器共享样式 |

### Grid 布局速查
| 概念 | 属性 |
|------|------|
| 行列定义 | `grid-template-columns` / `grid-template-rows` |
| 自动行列 | `grid-auto-columns` / `grid-auto-rows` |
| 间距 | `gap` / `row-gap` / `column-gap` |
| 对齐 | `justify-content` / `align-content` / `justify-items` / `align-items` |
| 单项对齐 | `justify-self` / `align-self` |
| 合并行列 | `grid-column: 1/3` / `grid-row: 2/4` |
| 区域命名 | `grid-template-areas` + `grid-area` |
| 自动填充 | `auto-fill`（等宽留白） vs `auto-fit`（最大等宽无白） |
| fr 单位 | 按比例分配剩余空间 |

### Canvas vs SVG
| 维度 | Canvas | SVG |
|------|--------|-----|
| 本质 | 位图（缩放失真） | 矢量图 |
| 动画 | 性能好 | 性能一般 |
| 交互 | 复杂（需坐标换算） | 简单（DOM 事件） |
| 场景 | 3D/高性能图形/游戏 | 地图/图表 |

### 层叠上下文
背景 < z-index↓ < block < float < inline/inline-block < z-index:0 < z-index↑

## 引用来源
- [[../raw/Front-end/HTML&CSS.md]]

## 关联笔记
- [[frontend/scss]] — SCSS 预处理器的 CSS 增强
- [[frontend/coding-standards]] — HTML/CSS 编码规范
- [[frontend/browser]] — 浏览器渲染流程中的 CSS 解析

## 待补充/疑问
- Flex 布局详解（当前仅覆盖 Grid）
- CSS 动画与过渡（animation/transition/keyframes）
