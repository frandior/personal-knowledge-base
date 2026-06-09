---
title: 测试金字塔模型
status: ready
aliases:
  - 测试金字塔
  - test pyramid
  - testpyramid
  - 软件测试层次
source:
  - ../raw/Front-end/Tests.md
tags:
  - domain/testing
  - concept/architecture
---

## 核心内容

### 三层结构
- **底层 — 单元测试**：多而快，验证单一函数/组件（Vitest/Jest）
- **中层 — 集成测试**：适中数量，验证模块间交互含 API/DB（Cypress）
- **顶层 — E2E 测试**：少但全面，验证关键用户流程（Playwright）

### 比例原则
```
    /\         E2E（少而全面）
   /  \
  /    \      集成测试（适中）
 /______\
/________\    单元测试（多而快）
```

## 引用来源
- [[../raw/Front-end/Tests.md]]

## 关联笔记
- [[testing/vitest]]
- [[testing/playwright]]
- [[testing/cypress]]

## 待补充/疑问
- 前端 vs 后端测试策略差异
- 覆盖率目标：行覆盖/分支覆盖/函数覆盖
