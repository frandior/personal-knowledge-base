---
title: 前端编码规范
aliases:
  - 编码规范
  - 命名规范
  - ESLint
  - Stylelint
  - Commitlint
  - Vue 规范
  - 前端工程化
status: draft
source:
  - [[../raw/Front-end/Coding Standards​.md]]
  - [[../raw/Front-end/Eslint9.md]]
tags:
  - domain/frontend
  - concept/standards
---

## 核心内容

### 命名规范总览
| 类型 | 规范 | 示例 |
|------|------|------|
| 项目/目录 | 小写 + 中划线 | `mall-management-system` |
| JS/TS 变量 | 小驼峰 | `localValue` |
| 常量 | 全大写 + 下划线 | `MAX_STOCK_COUNT` |
| Vue 组件 | PascalCase（多单词） | `TodoItem.vue` |
| CSS 类名 | 小写 + 中划线 | `.main-title` |

### Vue 项目目录结构
```
src/
├── api/           # API 接口（与后端 Controller 一一对应）
├── assets/        # 静态资源（images/icons/styles）
├── components/    # 公共组件（PascalCase 命名）
├── constants/     # 枚举、全局常量
├── router/        # 路由（按业务拆分文件）
├── store/         # 状态管理（按业务拆分文件）
└── views/         # 页面视图（按模块分目录）
```

### ESLint 9 + antfu 方案
- **核心**：`@antfu/eslint-config` 替代传统 ESLint + Prettier
- Node ≥ 20，pnpm ≥ 9
- 配置 `eslint.config.mjs`（扁平配置，废弃 `.eslintrc`）
- VS Code 保存自动修复：`"source.fixAll.eslint": "explicit"`

### Git 提交规范（Husky + Commitlint）
| 类型 | 说明 |
|------|------|
| `feat` | 新增功能 |
| `fix` | 修复缺陷 |
| `refactor` | 代码重构 |
| `docs` / `style` / `test` / `chore` | 文档/格式/测试/工具 |

提交格式：`type(scope): subject`

### Stylelint 配置
- 基于 `stylelint-config-standard` + `stylelint-config-recess-order`
- 不同文件类型用不同解析器（CSS/SCSS/Less/HTML）
- 配置 `stylelint.config.mjs`

## 引用来源
- [[../raw/Front-end/Coding Standards​.md]]
- [[../raw/Front-end/Eslint9.md]]

## 关联笔记
- [[frontend/vue3]] — Vue3 组件规范的实际应用
- [[frontend/scss]] — CSS/SCSS 编码细节
- [[tools/git]] — Git commit 工作流

## 待补充/疑问
- Prettier 与 ESLint 的职责划分争议
- 不同团队规模的规范裁剪建议
