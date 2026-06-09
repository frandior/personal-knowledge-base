---
title: Playwright E2E 测试
status: ready
aliases:
  - playwright
  - Playwright
  - E2E测试
  - 端到端测试
source:
  - ../raw/Front-end/Tests.md
tags:
  - domain/testing
  - concept/e2e-test
---

## 核心内容

### 登录流程示例
```ts
test('User can login', async ({ page }) => {
  await page.goto("https://example.com/login");
  await page.fill("#username", "testuser");
  await page.fill("#password", "password");
  await page.click("button[type='submit']");
  await expect(page).toHaveURL("https://example.com/dashboard");
});
```

### 特性
- 多浏览器支持（Chromium/Firefox/WebKit）
- 自动等待元素可见
- 丰富的选择器 API
- 支持移动端模拟

## 引用来源
- [[../raw/Front-end/Tests.md]]

## 关联笔记
- [[testing/test-pyramid]]
- [[testing/vitest]]
- [[testing/cypress]]

## 待补充/疑问
- Playwright 配置：baseURL、多项目
- Trace Viewer 调试技巧
- 移动端测试
