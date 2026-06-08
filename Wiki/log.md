---
title: 操作日志
status: ready
source_count: 0
last_reviewed: 2026-06-08
sensitivity: internal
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
- **新建页面（13个）**：spring, database, mybatis, message-queue, docker, elasticsearch, architecture, testing, yudao（内容页）+ Concepts, Entities, Practice, Resource（填充已有空页面）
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

## [2026-06-08] lint | 全量 Wiki 质量检查
- **触发**：执行 `Prompt/Lint.md` 校验流程
- **检查范围**：16 个 Wiki 页面（13 内容页 + 3 元信息页）+ Template
- **发现问题**：12 个（🔴高 3 / 🟡中 6 / 🟢低 3）
  - `link-001` 🔴：`[[java-core]]` 全局断裂 — 文件名为 Concepts.md
  - `ref-001` 🔴：architecture.md 的 source_count 不匹配
  - `ref-002` 🔴：Concepts.md 的 source_count 不匹配
  - `fmt-001` 🟡：全部页面含未定义的 `owners` 字段
  - `fmt-002` 🟡：全部页面缺失 `tags` 字段
  - `dup-001` 🟡：BaseMapperX 在 mybatis + yudao 中重复
  - `link-002` 🟡：testing 页面孤立
- **前瞻性建议**：23 个未摄入 Raw 文件、5 个建议新建页面、5 个探索方向
- **报告**：[[../Report/20260608-lint-report.md]]

## [2026-06-08] fix | 修复 Lint 发现的 3 个高优问题
- **触发**：[[../Report/20260608-lint-report.md]] 修复建议
- **修复内容**：
  - `link-001`：Concepts.md → 重命名为 `java-core.md`，旧文件标记废弃。`[[java-core]]` 全局链接恢复
  - `ref-001`：architecture.md `source_count: 1` → `2`
  - `ref-002`：java-core.md `source_count: 2` → `1`
- **涉及文件**：java-core.md（新建）, Concepts.md（废弃）, architecture.md, Index.md

## [2026-06-08] optimize | Agent 使用体验优化（5 项改进）
- **触发**：用户反馈"当前这套个人知识库如何给 Agent 使用"
- **优化内容**：
  1. **Prompt 模板增强**：Ingest/Query/Lint 三个文件均新增「Agent 执行契约」章节，明确输入/输出/副作用/成功标准
  2. **CLAUDE.md 自动路由**：新增「Agent 自动路由」章节，定义 4 种匹配模式（摄入/查询/校验/会话启动）和内部导航路径
  3. **Raw/Index.md**：新建 Raw 素材索引，标注 40 个文件的摄入状态（13 已摄入 / 27 未摄入）和三级优先级
  4. **Wiki status 批量升级**：13 个内容页 status 从 `draft` → `ready`（全部 lint 问题已修复）
  5. **Index & log 同步**：更新 Index.md 状态概览、页面列表、引用来源；更新 log.md 时间线
- **涉及文件**：Prompt/Ingest.md, Prompt/Query.md, Prompt/Lint.md, CLAUDE.md, Raw/Index.md（新建）, Wiki/Index.md, Wiki/log.md, 全部 13 个 Wiki 内容页（status 更新）

## [2026-06-08] fix | 修复 Lint 发现的全部中低优问题
- **触发**：[[../Report/20260608-lint-report.md]] 修复建议
- **修复内容**：
  - `fmt-001`：Template.md 补充 `owners` 字段定义（全部内容页已有，无需修改）
  - `fmt-002`：全部 13 个内容页补充 `tags` 字段（backend/devops/frontend 分类）
  - `dup-001`：mybatis.md 中 BaseMapperX 详细描述 → 简短摘要 + `[[yudao]]` 链接，消除逐字重复
  - `link-002`：testing.md 补充关联页面 → spring + practice + architecture；反向链接同步添加
  - `dup-002`：architecture.md Spring Security 待补充 → 改为引用 `[[spring]]`
  - `link-003`：Index.md 关联矩阵同步更新（4 行变更）；孤立页面检查清零
- **涉及文件**：Template.md, 全部 13 个内容页, Index.md, testing.md, mybatis.md, architecture.md, spring.md, Practice.md

## 引用来源
- 本文档为项目元信息，不引用外部 Raw 素材

## 关联页面
- [[Index]]
- [[../CLAUDE.md]]

## 待补充/疑问
- 每次 ingest 操作后需追记日志条目
