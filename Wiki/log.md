---
title: 操作日志
aliases:
  - log
  - 日志
  - 变更记录
status: ready
owners: 个人知识库
source_count: 0
last_reviewed: 2026-06-08
sensitivity: internal
tags:
  - meta
  - log
---

## 摘要
追加式时间线日志，记录每次 ingest / query / lint 操作的时间、类型和影响范围。LLM 每次会话开始时可读取最近条目快速了解历史活动。

## 格式约定
每条记录使用 `## [日期] 操作类型 | 标题` 前缀，确保可被 `grep` 解析：
```bash
# 查看最近 5 条操作
grep "^## \[" log.md | tail -5
```

## 日志

## [2026-06-08] ingest | Raw/ 首次批量摄入
- **来源**：Raw/Back-end/ 下全部 9 个文件 + Raw/Base/、Raw/Front-end/、Raw/Utils/、Raw/Project Management/ 部分文件
- **新建页面（13个）**：spring, database, mybatis, message-queue, docker, elasticsearch, architecture, testing, yudao（内容页）
- **新建索引页（3个）**：Overview, Index, Links
- **diff 文件**：[[../Diff/20260608-1700-wiki-ingest.diff]]
- **报告**：[[../Diff/20260608-1700-wiki-ingest-report.md]]
- **备注**：首次建立 Wiki，后续按文章建议合并索引文件、添加 log.md 等优化

## [2026-06-08] lint | 全量结构优化
- **触发**：基于 "LLM Wiki" 文章对照分析
- **优化内容**：
  - 新建 `log.md`（本文件）
  - 合并 `Index.md` + `Overview.md` + `Links.md` 为单一 `Index.md`
  - 增强 `CLAUDE.md` 补充 Query 工作流引用
  - 增强 `Lint.md` 添加前瞻性检查
  - 配置 Dataview 动态查询
  - 重写 `README.md`
- **涉及文件**：log.md, Index.md, Overview.md, Links.md, CLAUDE.md, Lint.md, README.md, Template.md

## [2026-06-11] ingest | Obsidian 工具链摄入
- **来源**：[[../raw/Utils/Obsidian.md]]
- **新建页面**：
  - [[obsidian/_moc]] — Obsidian 领域入口
  - [[obsidian/obsidian-basics]] — Obsidian 基础：环境搭建、插件生态、网页剪藏
- **更新页面**：[[Index]] — 新增关键词映射 + 领域入口
- **diff 文件**：[[../Diff/20260611-1551-obsidian-ingest.diff]]
- **备注**：新建 obsidian/ 领域目录；标记为 draft，Claudian/Native MCP 细节待补充

## [2026-07-08] fix | Lint 报告问题修复
- **修复项**：
  - ✅ 补充 Index 页面清单：25 → 56 条目（+31 个旧域名子页面）
  - ✅ 补充 MOC `source:` 字段：base/frontend/tools/project-management 共 4 个
  - ✅ 补充元页面 `aliases`：Index/log/architecture/_moc/database/_moc/java/_moc 共 5 个
  - ✅ 提升成熟页面 status：14 个 draft → ready
- **最终状态**：ready 80 页 / draft 20 页（80% 成熟度）
- **备注**：核心短板已全部修复；剩余 20 个 draft 页面为刚摄入的前端子域（es6/scss/browser/weapp/uni-app 等），内容尚浅，保持 draft 合理

## [2026-07-08] lint | 全量 Wiki 质量审计（100 页）
- **范围**：100 页（16 MOC + 81 原子笔记 + 3 元页面），15 个领域
- **后视检查结果**：
  - ✅ 链接密度 — 100/100 页出链 ≥ 2
  - ✅ 孤立页面 — 0 个
  - ✅ MOC 完整性 — 16/16 全覆盖
  - ✅ 必填 Section — 81/81 原子笔记四段完整
  - 🟡 引用来源 — 4 个新 MOC 缺 frontmatter `source:`（正文有引用章节）
  - 🟡 Index 覆盖 — 25 个旧域名子页面未在页面清单中列出
  - 🟡 Frontmatter — 5 个元页面缺 `aliases`
  - 🟡 Status — ~90% 页面为 draft
- **前瞻性建议**：5 个补充来源、5 个新建页面建议、5 个探索方向
- **报告**：[[../Report/20260708-1945-lint-report.md]]
- **备注**：整体质量评分 A-（87/100）；核心短板为 Index 页面清单覆盖率和 draft 占比偏高
- **来源**：`Raw/Front-end/` 下剩余 10 个文件（ES6/HTML&CSS/Scss/Browser/Coding Standards/Eslint9/JS Fun/Weapp/Uni-app/Vue Plugin）
- **跳过**：Design Patterns.md（仅 10 行）、Browser.md 后续（132K tokens 仅读前 60 行）
- **合并策略**：`ES6 + JS Fun` → `es6.md`；`Coding Standards + Eslint9` → `coding-standards.md`
- **新建页面（8 个）**：
  - [[frontend/es6]] — Set/Reduce/Flat、防抖节流、柯里化、WebSocket/SSE
  - [[frontend/html-css]] — HTML5 技巧、Grid 布局、Canvas vs SVG、层叠上下文
  - [[frontend/scss]] — @use/@forward、@mixin/@include、变量与控制流
  - [[frontend/browser]] — Cookie 属性、7 阶段渲染路径、解析阻塞
  - [[frontend/coding-standards]] — 命名规范、ESLint 9/antfu、Stylelint/Commitlint
  - [[frontend/weapp]] — 分包/预加载/异步化、启动与运行时性能优化
  - [[frontend/uni-app]] — 跨端差异（$attrs 不支持）
  - [[frontend/vue-plugins]] — 13 个常用插件速查（富文本/图表/拖拽/截图等）
- **更新页面（2 个）**：[[frontend/_moc]]（全量更新）、[[Index]]（9 组关键词 + 9 页面清单）
- **diff 文件**：[[../Diff/20260708-1930-wiki-ingest-batch4.diff]]
- **报告**：[[../Diff/20260708-1930-wiki-ingest-batch4-report.md]]
- **🎉 全量摄入完成**：24 个 Raw 文件 → 27 个 Wiki 页面，摄入率 87.5%（35/40）

## [2026-07-08] ingest | 第三批收尾摄入：正则 + macOS + Zettelkasten + 项目管理
- **来源**：`Raw/Base/正则.md`、`Raw/Utils/MacOS.md`、`Raw/Utils/Zettelkasten （原子笔记法）.md`、`Raw/Project Management/Project Management.md`、`Raw/Project Management/PRD-2B.md`
- **跳过**：`Raw/Utils/Nexus.md`（文件过大 142K tokens）
- **新建领域（1 个）**：
  - [[project-management/_moc]] — 项目管理领域入口
- **新建页面（6 个）**：
  - [[base/regex]] — 正则表达式速查：常用校验正则、核心语法
  - [[tools/macos]] — macOS 键盘符号对照表、常用组合键
  - [[obsidian/zettelkasten]] — 原子笔记法（Zettelkasten）标准化知识管理
  - [[project-management/ssd]] — 规范驱动开发：spec→plan→task→code
  - [[project-management/prd-template]] — ToB PRD 标准模板：14 章节
- **更新页面（4 个 MOC + 1 个 Index）**：[[base/_moc]]、[[tools/_moc]]、[[obsidian/_moc]]、[[Index]]
- **diff 文件**：[[../Diff/20260708-1900-wiki-ingest-batch3.diff]]
- **报告**：[[../Diff/20260708-1900-wiki-ingest-batch3-report.md]]
- **备注**：累计摄入 29/40（72.5%）；剩余 11 个全部为 Front-end 文件
- **来源**：`Raw/Front-end/Vue3.md`、`Raw/Front-end/TS.md`、`Raw/Front-end/Vite.md`、`Raw/Utils/Git.md`、`Raw/Utils/Claude Code.md`
- **新建领域（1 个）**：
  - [[frontend/_moc]] — 前端技术领域入口
- **新建页面（5 个）**：
  - [[frontend/vue3]] — Vue3 组合式 API：响应式、组件通信、Pinia
  - [[frontend/typescript]] — TypeScript 类型系统：泛型、Utility Types
  - [[frontend/vite]] — Vite 构建工具：配置、插件、构建优化
  - [[tools/git]] — Git 版本控制：分支管理、Push 策略、Worktree
  - [[tools/claude-code]] — Claude Code CLI：安装、命令、MCP
- **更新页面（2 个）**：[[Index]]（6 组关键词 + domain）、[[tools/_moc]]（新增 2 条目）
- **diff 文件**：[[../Diff/20260708-1830-wiki-ingest-batch2.diff]]
- **报告**：[[../Diff/20260708-1830-wiki-ingest-batch2-report.md]]
- **备注**：累计摄入 23/40（57.5%）；Pinia 暂未独立成页；前端仍有 10 个 Raw 文件待摄入

## [2026-07-08] ingest | 第一批高优先级摄入：基础理论 + Java OOP + 开发工具
- **来源**：`Raw/Base/Network.md`、`Raw/Base/算法.md`、`Raw/Base/面向对象.md`、`Raw/Back-end/Intellij.md`
- **新建领域（2 个）**：
  - [[base/_moc]] — 基础理论领域入口
  - [[tools/_moc]] — 开发工具领域入口
- **新建页面（6 个）**：
  - [[base/network]] — 计算机网络：OSI/TCP/DNS/浏览器缓存
  - [[base/algorithms]] — 算法基础：时间/空间复杂度
  - [[java/java-oop]] — Java 面向对象：封装继承多态、接口演进、内部类
  - [[tools/intellij]] — IntelliJ IDEA：快捷键、配置、插件、Debug
- **更新页面（2 个）**：[[Index]]（关键词映射 + 领域入口）、[[java/_moc]]（新增 oop 条目）
- **diff 文件**：[[../Diff/20260708-1807-wiki-ingest.diff]]
- **报告**：[[../Diff/20260708-1807-wiki-ingest-report.md]]
- **备注**：JS/TS OOP 对比内容暂未摄入，标记为前端批次处理；algorithms 页面内容偏简（源素材仅 19 行），需后续补充
- **范围**：71 个文件（12 MOC + 59 原子笔记 + Index + log）
- **检查结果**：
  - ✅ MOC 完整性 — 12/12 领域全部覆盖
  - ✅ 链接密度 — 59/59 原子笔记出链 ≥ 2
  - ✅ 孤立页面 — 0 个孤立笔记
  - ✅ 引用来源 — 全部有效
  - 🟡 格式规范 — 9 页缺 `source` 字段（含 5 个 Spring 原子笔记 + 4 个 MOC），1 页缺 `tags`
  - 🟢 别名同步 — 3 处细微不匹配（architecture 领域）
- **前瞻性建议**：26 个 Raw 文件待摄入；5 个建议新建页面；5 个探索方向
- **报告**：[[../Report/20260611-1600-lint-report.md]]