---
title: 摄入报告 — 第二批中优先级（前端核心 + 工具链）
date: 2026-07-08
type: ingest
batch: 第二批（中优先级）
status: pending-review
---

## 涉及文件

| Raw 源文件 | Wiki 目标 | 操作 |
|-----------|----------|------|
| `Raw/Front-end/Vue3.md` | `Wiki/frontend/vue3.md` | 新建 |
| `Raw/Front-end/TS.md` | `Wiki/frontend/typescript.md` | 新建 |
| `Raw/Front-end/Vite.md` | `Wiki/frontend/vite.md` | 新建 |
| `Raw/Utils/Git.md` | `Wiki/tools/git.md` | 新建 |
| `Raw/Utils/Claude Code.md` | `Wiki/tools/claude-code.md` | 新建 |

## 新建页面（5 个原子笔记 + 1 个 MOC）

| 页面 | 领域 | 行数 | 状态 |
|------|------|:--:|------|
| `Wiki/frontend/_moc.md` | 前端技术 | 33 | draft |
| `Wiki/frontend/vue3.md` | 前端技术 | 84 | draft |
| `Wiki/frontend/typescript.md` | 前端技术 | 64 | draft |
| `Wiki/frontend/vite.md` | 前端技术 | 80 | draft |
| `Wiki/tools/git.md` | 开发工具 | 64 | draft |
| `Wiki/tools/claude-code.md` | 开发工具 | 74 | draft |

## 更新页面（2 个）

| 页面 | 变更内容 |
|------|---------|
| `Wiki/tools/_moc.md` | 新增 `git`、`claude-code` 原子笔记条目 + 引用来源 + 移除已完成的待补充项 |
| `Wiki/Index.md` | 新增 6 组关键词映射 + `frontend` 领域入口 + 7 个页面清单 |

## 变更摘要

### 1. Vue3 组合式 API（`frontend/vue3.md`）
- 响应式核心 7 API 对照表（ref/reactive/toRef/computed/watch/customRef）
- 4 种组件通信方式矩阵（props/emits/v-model/provide-inject）
- v-model 演进：传统写法 vs `defineModel`（3.4+）
- 7 个高级特性速览（Teleport/Suspense/defineAsyncComponent 等）
- Pinia 与 Vuex 5 维度对比 + `pinia-plugin-persist` 持久化配置
- 全局挂载的插件模式 + TS 声明合并
- **设计决策**：Pinia 暂未独立成页（源素材中 Pinia 是 Vue3 使用场景的一部分），标记为可拆分

### 2. TypeScript 类型系统（`frontend/typescript.md`）
- 4 种基础类型速查（never/void/tuple/enum）
- 9 个 Utility Types 速查表（Partial → ExtractPropTypes）
- 泛型核心模式 + 命名约定（T/K/V/E/R）
- 类与接口的 TypeScript 特性（修饰符/构造器简写/接口继承类）
- 声明空间（HTMLElement/Event/Plugin/namespace/declare module）

### 3. Vite 构建工具（`frontend/vite.md`）
- 环境变量、路径别名、CSS 模块化配置
- 5 种构建优化策略（分包/压缩/CDN/内联/多入口）
- 代理配置 + 插件钩子执行顺序
- 5 个常用插件速查（auto-import/mock/checker/compression/cdn-import）
- 动态资源加载两种方式（动态 import vs new URL）

### 4. Git 版本控制（`tools/git.md`）
- 基本工作流 + 分支管理命令速查
- Push 策略 5 维度对比表（simple/upstream/current/matching/nothing）
- Git Worktree 命令参考
- 日志筛选常用选项

### 5. Claude Code CLI（`tools/claude-code.md`）
- macOS/Windows 安装命令
- 配置文件体系（`.claude.json` / `settings.json` / `.mcp.json`）
- 会话命令 + 前缀触发器（5 种符号）
- 常用内置命令速查表
- 场景切换模式（auto-accept/plan mode/bypass permissions）
- 自定义命令和 MCP 管理

## 未确定项

| 问题 | 建议 |
|------|------|
| `vue3.md` 行数偏多（84 行） | 核心内容约 50 行，后续 Pinia + Proxy 可拆分独立页 |
| Pinia 是否独立成页 | 当前标记为可拆分，建议用户决策 |
| 源素材 `面向对象.md` 中 JS class/freeze/seal 内容 | 未摄入，可放入未来 ES6 页面 |
| 前端领域仍缺 10 个 Raw 文件 | ES6/HTML&CSS/浏览器原理等待后续摄入 |

## 累计进度

| 批次 | 新增页面 | 状态 |
|------|:--:|------|
| 第一批（基础理论 + OOP + 工具） | 6 | ✅ |
| 第二批（前端核心 + Git/Claude Code） | 6 | ✅ |
| **累计** | **12** | — |

```
已摄入: 23/40 (57.5%)  ← 之前 14/40 (35%)
未摄入: 17/40 (42.5%)
```

## 符合性检查

- [x] 关键结论标注了 `../raw/xxx/xxx.md` 引用来源
- [x] 不确定内容已标记「待补充/疑问」
- [x] Diff 文件已生成 → `Diff/20260708-1830-wiki-ingest-batch2.diff`
- [x] Index.md 已同步更新
- [x] MOC 已同步更新
- [x] 无删除已有 Wiki 页面
- [x] 无修改 Raw/ 目录

## Diff 文件
- [[20260708-1830-wiki-ingest-batch2.diff]]（含第一批未提交变更）
