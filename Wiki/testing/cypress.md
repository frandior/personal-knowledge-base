---
title: Cypress 集成测试
status: ready
aliases:
  - cypress
  - Cypress
  - 集成测试
  - 组件测试
source:
  - ../raw/Front-end/Tests.md
tags:
  - domain/testing
  - concept/integration-test
---

## 核心内容

### 适用场景
- API 请求测试（拦截/断言）
- 页面交互验证
- 组件测试（Cypress Component Testing）

### 相比 Playwright 的特点

| 维度 | Cypress | Playwright |
|------|---------|------------|
| 定位 | 集成/组件测试 | E2E 测试 |
| 语言 | 仅 JavaScript | JS/Python/Java/.NET |
| 调试 | 时间旅行快照 | Trace Viewer |

## 引用来源
- [[../raw/Front-end/Tests.md]]

## 关联笔记
- [[testing/test-pyramid]]
- [[testing/playwright]]
- [[testing/vitest]]

## 待补充/疑问
- Cypress 的自定义命令封装
- 网络请求拦截模式
- 与 CI/CD 集成配置
