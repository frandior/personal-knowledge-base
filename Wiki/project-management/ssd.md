---
title: 规范驱动开发（SSD）
aliases:
  - SSD
  - 规范驱动开发
  - spec-driven development
  - Spec → Plan → Task → Code
  - AI 开发工作流
status: ready
source: [[../raw/Project Management/Project Management.md]]
tags:
  - domain/project-management
  - concept/methodology
---

## 核心内容

### 四阶段流水线
```
[需求 PRD] → A.定义目标(spec.md) → B.技术规划(plan.md) → C.任务分解(task.md) → D.自动化执行(code)
```

| 阶段 | 目标 | 输入 | 核心活动 | 输出 |
|------|------|------|---------|------|
| **A. 定义目标** | 澄清做什么和为什么 | 需求文档 PRD | 人机协作头脑风暴 | `spec.md` |
| **B. 技术规划** | 决定如何做 | `spec.md` | Agent 技术选项和架构设计 | `plan.md` |
| **C. 任务分解** | 一步步怎么做 | `plan.md` | Agent 分析方案并拆解可执行任务 | `task.md` |
| **D. 自动化执行** | 生成产物 | `task.md` | Agent 逐一执行任务 | 代码 |

### 核心思想
- **文档驱动**：每一阶段产出标准化文档作为下一阶段的输入
- **人机协作**：A 阶段需要人类参与决策，B/C/D 由 Agent 逐步自动化
- **关注点分离**：战略(Why) → 架构(How) → 执行(What) 三层解耦
- **可追溯**：代码 ← task ← plan ← spec ← PRD，完整溯源链

### 与当前知识库的关系
本知识库的 `Prompt/` 目录本身就是 SSD 思想的应用：
- `Prompt/Ingest.md` ↔ spec（知识摄入的目标/方案）
- `Prompt/Query.md` ↔ plan（查询流程的技术方案）
- `Prompt/Lint.md` ↔ task（质量检查的执行步骤）

## 引用来源
- [[../raw/Project Management/Project Management.md]]

## 关联笔记
- [[project-management/prd-template]] — PRD 是 SSD 的起点
- [[tools/claude-code]] — Claude Code 是 SSD 流程中 D 阶段的执行引擎
- [[obsidian/zettelkasten]] — 原子笔记的标准化思想与 SSD 的标准化流程异曲同工

## 待补充/疑问
- 与传统瀑布模型/敏捷开发的对比
- spec.md / plan.md / task.md 的具体模板和最佳实践
