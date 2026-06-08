# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 仓库概览

这是个人 Obsidian 知识库（Wiki），采用「原始素材 → Wiki 页面」的双层知识管理架构。核心流程：从 `Raw/` 摄入原始笔记 → 提炼加工写入 `Wiki/` → 定期校验质量。

## 目录结构

```
/
├── CLAUDE.md          # 本文件 — LLM 行为规则
├── README.md          # 仓库说明
├── Raw/               # 【只读】原始素材，禁止修改
│   ├── Back-end/      # 后端技术（Java/Spring/Docker/SQL 等）
│   ├── Front-end/     # 前端技术（Vue3/TS/Vite 等）
│   ├── Base/          # 基础理论（网络/算法/OOP 等）
│   ├── Utils/         # 工具链（Git/MacOS/Claude Code 等）
│   └── Project Management/  # 项目管理（PRD/方法论）
├── Wiki/              # 【可写】加工后的知识页面
│   ├── Template.md    # Wiki 页面模板（含 YAML frontmatter 规范）
│   ├── Overview.md    # Wiki 总览索引（需同步更新）
│   ├── Index.md       # 页面索引（需同步更新）
│   ├── Links.md       # 页面关联索引（需同步更新）
│   ├── Concepts.md    # 核心概念
│   ├── Entities.md    # 实体定义
│   ├── Practice.md    # 实践记录
│   └── Resource.md    # 资源汇总
├── Prompt/            # LLM 工作流提示词模板
│   ├── Ingest.md      # 摄入流程：Raw → Wiki
│   └── Lint.md        # 校验流程：Wiki 质量检查
├── Diff/              # 待审核的 diff 文件（重要修改需走此目录）
├── Report/            # 校验报告输出目录
└── Clippings/         # 网页剪藏暂存
```

## 核心工作流

### 1. 知识摄入（Raw → Wiki）
关联提示词：`Prompt/Ingest.md`
- 读取 `Raw/` 下的新素材
- 优先更新 `Wiki/` 中已有页面，不新建重复页面
- 关键结论必须标注引用来源（格式：`../raw/xxx/xxx.md`）
- 不确定内容标记为「待补充/疑问」
- 更新后同步维护 `Overview.md` 和 `Links.md`
- **重要修改必须生成 diff 文件到 `Diff/` 目录，等待人类审核**

### 2. 知识校验（Wiki 质量检查）
关联提示词：`Prompt/Lint.md`
- 检查引用来源完整性
- 检查页面关联合理性（无效链接、强制链接）
- 检查格式规范性（标题层级、标签）
- 检查内容一致性（同一概念在不同页面的释义）
- 检查重复或零散页面，提出合并建议
- 生成校验报告到 `Report/` 目录

## Wiki 页面规范

### YAML Frontmatter
```yaml
---
title: 【页面主题】
status: draft/ready/review    # 状态标记
source_count: 【引用素材数量】
last_reviewed: 【最后审核日期】
sensitivity: internal/public  # 敏感级别
---
```

### 页面结构
| 区块 | 说明 |
|------|------|
| 摘要 | 1-2 句概括核心内容，方便快速识别关联 |
| 核心内容 | 结构化撰写，二级/三级标题拆分，避免大段文字 |
| 引用来源 | 列出所有引用路径，`../raw/xxx/xxx.md` |
| 关联页面 | Obsidian 链接格式 `[[页面名称]]` |
| 待补充/疑问 | 不确定点、需人类补充的内容 |

### 引用格式
- 所有关键结论必须标注来源路径
- 格式：`../raw/Back-end/Java.md`
- 无来源的关键结论必须标记为「待补充/疑问」

## Obsidian 插件

| 插件 | 用途 |
|------|------|
| obsidian-git | 版本控制与同步 |
| realclaudian | LLM 对话集成 |
| table-editor-obsidian | 表格编辑增强 |

## 硬性规则

1. **Raw/ 目录只读** — 禁止修改、删除、重命名任何文件
2. **优先更新现有页面** — 除非没有相关主题，否则不新建页面
3. **所有内容必须引用原始素材** — 无来源不写入
4. **不确定内容标记「待补充/疑问」** — 禁止作为确定结论
5. **页面关联需合理** — 禁止强制链接无关页面
6. **更新 Wiki 后同步更新 `Overview.md` 和 `Links.md`**
7. **禁止删除 Wiki 页面** — 需废弃时标记为「废弃」，保留历史版本
8. **重要修改生成 diff** — 放在 `Diff/` 目录，等待人类审核后再提交

## 常用命令

```bash
# 查看仓库状态
git status

# 查看未推送变更
git log --oneline --branches --not --remotes

# 生成 diff 供审核
git diff -- Wiki/ > "Diff/$(date +%Y%m%d-%H%M)-描述.md"
```
