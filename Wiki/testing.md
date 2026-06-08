---
title: 测试体系
status: ready
owners: 个人知识库
source_count: 1
last_reviewed: 2026-06-08
sensitivity: internal
tags:
  - frontend
  - testing
---

## 摘要
软件测试三层金字塔模型：单元测试（Vitest/Jest）→ 集成测试（Cypress）→ 端到端测试（Playwright）。前端测试技术栈快速参考。

## 核心内容

### 测试金字塔
- **底层** - 单元测试：多而快，验证单一函数/组件
- **中层** - 集成测试：适中，验证模块间交互（含 API、DB）
- **顶层** - E2E：少但全面，验证关键用户流程

### 前端测试工具栈
| 层级   | 推荐工具       | 技术点                                                         |
| ---- | ---------- | ----------------------------------------------------------- |
| 单元测试 | Vitest     | vitest + @vitest/coverage-v8 + @testing-library/vue + jsdom |
| 集成测试 | Cypress    | API 请求测试、页面交互                                               |
| E2E  | Playwright | 模拟用户操作、多浏览器支持                                               |

### Vitest 快速配置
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

### Playwright E2E 示例
```ts
test('User can login', async ({ page }) => {
  await page.goto("https://example.com/login");
  await page.fill("#username", "testuser");
  await page.fill("#password", "password");
  await page.click("button[type='submit']");
  await expect(page).toHaveURL("https://example.com/dashboard");
});
```

## 引用来源
- [[../raw/Front-end/Tests.md]]

## 关联页面
- [[spring]]（Spring Boot 测试集成）
- [[practice]]（部署流程中需验证测试）
- [[architecture]]（测试在架构设计中的位置）

## 待补充/疑问
- 后端 Java 测试框架 JUnit5 + Mockito
- 测试覆盖率阈值设定策略
