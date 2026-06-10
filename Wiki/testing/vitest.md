---
title: Vitest 单元测试
status: ready
aliases:
  - vitest
  - Vitest
  - 单元测试
  - unit test
  - @testing-library
source: [[../raw/Front-end/Tests.md]]
tags:
  - domain/testing
  - concept/unit-test
---

## 核心内容

### 快速配置
```ts
// vitest.config.ts
export default defineConfig({
  test: {
    globals: true,
    environment: "jsdom",
    setupFiles: ["./test-setup.ts"],
  },
});

// 运行：vitest --coverage
```

### 技术栈

| 工具 | 用途 |
|------|------|
| `vitest` | 测试运行器 |
| `@vitest/coverage-v8` | 覆盖率报告 |
| `@testing-library/vue` | Vue 组件测试 |
| `jsdom` | 浏览器环境模拟 |

## 引用来源
- [[../raw/Front-end/Tests.md]]

## 关联笔记
- [[testing/test-pyramid]]
- [[testing/cypress]]
- [[testing/playwright]]

## 待补充/疑问
- Vue 组件测试进阶：异步、Pinia、Router
- Mock 策略：API 请求模拟
