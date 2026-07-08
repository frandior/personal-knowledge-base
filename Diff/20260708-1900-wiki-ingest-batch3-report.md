---
title: 摄入报告 — 第三批收尾（Base + Utils + PM）
date: 2026-07-08
type: ingest
batch: 第三批（低优先级收尾）
status: pending-review
---

## 涉及文件

| Raw 源文件 | Wiki 目标 | 操作 |
|-----------|----------|------|
| `Raw/Base/正则.md` | `Wiki/base/regex.md` | 新建 |
| `Raw/Utils/MacOS.md` | `Wiki/tools/macos.md` | 新建 |
| `Raw/Utils/Zettelkasten （原子笔记法）.md` | `Wiki/obsidian/zettelkasten.md` | 新建 |
| `Raw/Utils/Nexus.md` | — | ⏭️ 跳过（文件过大 142K tokens） |
| `Raw/Project Management/Project Management.md` | `Wiki/project-management/ssd.md` | 新建 |
| `Raw/Project Management/PRD-2B.md` | `Wiki/project-management/prd-template.md` | 新建 |

## 新建页面（6 个原子笔记 + 1 个 MOC）

| 页面 | 领域 | 行数 | 状态 |
|------|------|:--:|------|
| `Wiki/base/regex.md` | 基础理论 | 48 | draft |
| `Wiki/tools/macos.md` | 开发工具 | 45 | draft |
| `Wiki/obsidian/zettelkasten.md` | Obsidian | 46 | draft |
| `Wiki/project-management/_moc.md` | 项目管理 | 26 | draft |
| `Wiki/project-management/ssd.md` | 项目管理 | 45 | draft |
| `Wiki/project-management/prd-template.md` | 项目管理 | 58 | draft |

## 更新页面（4 个 MOC + 1 个 Index）

| 页面 | 变更内容 |
|------|---------|
| `Wiki/base/_moc.md` | 新增 `regex` 条目 + 引用来源 |
| `Wiki/tools/_moc.md` | 新增 `macos` 条目 + 引用来源 |
| `Wiki/obsidian/_moc.md` | 新增 `zettelkasten` 条目 + 引用来源 |
| `Wiki/Index.md` | 新增 6 组关键词 + `project-management` 领域 + 7 个页面清单 |

## 变更摘要

### 1. 正则表达式速查（`base/regex.md`）
- 11 种常用校验正则（身份证/手机/邮箱/强密码/车牌/IP 等）
- 核心语法速查表
- 关联前端 Vue3 表单校验场景

### 2. macOS 键盘符号（`tools/macos.md`）
- 修饰键/编辑键/方向键/常用组合键 4 维度分类
- Symbol → Key → English 对照

### 3. 原子笔记法（`obsidian/zettelkasten.md`）
- 三大原则：标准化格式 + 原子化 + 密集链接
- 集装箱标准化的类比论证
- 与本知识库的 CLAUDE.md 设计哲学的呼应

### 4. 规范驱动开发 SSD（`project-management/ssd.md`）
- spec → plan → task → code 四阶段流水线
- 与本知识库 Prompt/ 目录体系的对应关系
- 人机协作 + 文档驱动 + 关注点分离

### 5. ToB PRD 模板（`project-management/prd-template.md`）
- 14 章节完整结构速览
- ToB vs ToC PRD 5 维度对比表
- 权限点命名规范（`resource:action`）+ 埋点通用属性

## 跳过文件

| 文件 | 原因 | 建议 |
|------|------|------|
| `Raw/Utils/Nexus.md` | 文件过大（142K tokens），疑似未处理的网页剪藏 | 先人工精简/分拆后再摄入 |

## 累计进度

| 批次 | 新增页面 | 状态 |
|------|:--:|------|
| 第一批（基础理论 + OOP + 工具） | 6 | ✅ |
| 第二批（前端核心 + Git/Claude Code） | 6 | ✅ |
| 第三批（正则/MacOS/Zettelkasten/PM） | 7 | ✅ |
| **累计** | **19** | — |

```
已摄入: 29/40 (72.5%)
未摄入: 11/40 (27.5%)  ← 全部为 Front-end 剩余文件
```

## 符合性检查

- [x] 关键结论标注引用来源
- [x] 不确定内容标记「待补充/疑问」
- [x] Diff 文件已生成 → `Diff/20260708-1900-wiki-ingest-batch3.diff`
- [x] Index.md 已同步更新
- [x] 所有 MOC 已同步更新
- [x] 无删除已有页面
- [x] 无修改 Raw/ 目录
- [ ] Nexus.md 因文件大小跳过

## Diff 文件
- [[20260708-1900-wiki-ingest-batch3.diff]]（含全部未提交变更）
