---
title: SCSS 预处理器
aliases:
  - Scss
  - Sass
  - SCSS
  - CSS 预处理器
  - @use
  - @forward
  - @mixin
status: draft
source: [[../raw/Front-end/Scss.md]]
tags:
  - domain/frontend
  - concept/scss
---

## 核心内容

### @use vs @forward
| 维度 | `@use` | `@forward` |
|------|--------|-----------|
| 编译 | 引用编译（不合并） | 合并编译（透传） |
| 效果 | 需要 `命名空间.成员` 访问 | 调用方可直接访问 |
| 控制成员 | ❌ | ✅ `hide`/`show` |
| 添加前缀 | ❌ | ✅ `as prefix-*` |
| 配置模块 | ✅ `@use 'lib' with (...)` | ✅ `@forward 'lib' with (...)` |

### 核心指令速查
| 指令 | 用途 |
|------|------|
| `@mixin name($param)` + `@include` | 定义和调用可复用样式块 |
| `@content` | 在 mixin 中接收外部传入的样式块 |
| `@extend .class` / `%placeholder` | 继承已有样式（占位符不编译到 CSS） |
| `@function` + `@return` | 定义 SCSS 函数 |
| `@if` / `@else if` / `@else` | 条件编译 |
| `@each $var in $list` | 遍历数组/对象生成样式 |
| `@for $i from 1 through 4` | 循环计数（`through` 含末尾，`to` 不含） |
| `@while` | 条件循环 |
| `@at-root` | 跳出嵌套 |

### 变量特性
```scss
$black: #000 !default;         // !default 允许外部覆盖
$_color: blue;                 // 私有变量（_开头），不可外部引用
$variable2: global9 !global;   // !global 修改全局变量
```

### 插值
```scss
@mixin inline-animation($duration) {
  $name: inline-#{unique-id()};
  @keyframes #{$name} { @content; }
  animation-name: $name;
}
```

## 引用来源
- [[../raw/Front-end/Scss.md]]

## 关联笔记
- [[frontend/html-css]] — SCSS 编译为 CSS，Grid/Flex 等原生 CSS 布局
- [[frontend/coding-standards]] — CSS/SCSS 编码规范（嵌套深度、命名约定）
- [[frontend/vite]] — Vite 中 SCSS 全局变量注入配置

## 待补充/疑问
- Less 与 SCSS 语法对比
- SCSS 内置函数库（颜色/数学/字符串操作）
