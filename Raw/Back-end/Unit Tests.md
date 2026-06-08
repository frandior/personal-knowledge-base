[TOC]
# 单元测试

## 目的
  - 提高代码质量
  - 确保系统稳定性

## 分类
  - 静待测试：代码审查、静态分析
  - 动态测试：单元测试、集成测试、端到端测试

## 方案设计
1. 单侧
  - 验证单一功能
  - 主导开发，测试驱动开发
2. 集成
  - 验证模块交互逻辑
  - 单测后实施
3. 端到端
  - 验证最终用户体验
  - 优先**关键路径**

### 测试金字塔模型

- 底层：单测（多且快）
- 中层：集成测试（始终）
- 顶层：端到端（少但全面）

## 单测（Unit Test）

- 方法、组件作为测试单元
- 测试逻辑正确性，保证最终结果符合预期
- 工具框架
  - Vitest
  - Jest
  - Mocha + Chai

### Vitest

技术点：
- vitest
- @vitest/coverage-v8（覆盖率）
- @testing-library/vue(渲染)
- @testing-library/jest-dom（Dom环境）

> package命令 `vitest --coverage`

```ts
//test-setup.ts
import "@testing-library/jest-dom";

```

```ts
//vitest.config.ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    globals:true,
    environment: "jsdom",
    setupFiles:["./test-setup.ts"]
  }
})
```
```ts
// utils/index.test.ts
import { describle, it, expect } from 'vitest'

describle("期望加法 2+1===3"，()=>{
  it("测试加法函数",() => {
    const sum = (a,b) => a + b;
    expect(sum(1,2)).toBe(3)
  })
})
```
```ts
import { describle, it, expect, vi } from 'vitest'
import { render } from "@testing-library/vue";
import { Header } from "./Header";

describe("Header test",() => {
  test("Header test",async () => {
    const dom = await render(<Header />);
    expect(await dom.findAllByText("header")).toHaveProperty("data-name","header");
  })
  test("Header Content test",async () => {
    const hanldeClick = vi.fn();
    render(<Header />);
    const header = await screen.getByText("header");

    header.click();
    expect(header).toHaveClass("header");
    expect(handleClick).toBeCalled();
  })
})
```


## 集成测试（Integration Test）

- 测试多模块之间的交互
- 设计数据库、api外部依赖
- 工具框架：Cypress

```ts
import { describle,it,expect } from 'Cypress'

describe('API Integration Test', () => {
  it('should fetch user details', () => {
    cy.request('GET', 'http://localhost:3000/api/users/1').then((response) => {
// 检查状态码
      expect(response.status).to.eq(200);
      expect(response.body).to.have.property('name');
    });
  });
});
```

## 端到端测试（End-to-End Test 2e2）
- 站在用户角度，测试关键流程
- 模拟用户操作
- 工具和框架：Playright

技术点：
- playright
- @playright/test

```ts
// tests/login.spec.ts
const { test,expect } = require('@playwright/test');

test('User can login', async({page}) => {
  await page.goto("https://example.com/login");
  await page.fill("#username","testuser");
  await page.fill("#password","password");
  await page.click("button[type='submit']");
  await expect(page).toHaveURL("https://example.com/dashboard");
});

```