# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 仓库概览

这是个人 Obsidian 知识库（Wiki），采用「原始素材 → Wiki 页面 → 查询沉淀」的三层知识管理架构。核心理念：**LLM 增量构建和维护结构化 Wiki，人类负责策展素材、提出问题和决策方向。** 设计灵感来自 "LLM Wiki" 个人知识库模式。

核心流程：从 `Raw/` 摄入原始笔记 → 提炼加工写入 `Wiki/` → 用户查询时基于 Wiki 回答并沉淀有价值答案 → 定期校验质量。

## 目录结构

```
/
├── CLAUDE.md          # 本文件 — LLM 行为规则（Schema）
├── README.md          # 仓库架构说明
├── Raw/               # 【只读】原始素材，禁止修改
│   ├── Back-end/      # 后端技术（Java/Spring/Docker/SQL 等）
│   ├── Front-end/     # 前端技术（Vue3/TS/Vite 等）
│   ├── Base/          # 基础理论（网络/算法/OOP 等）
│   ├── Utils/         # 工具链（Git/MacOS/Claude Code 等）
│   └── Project Management/  # 项目管理（PRD/方法论）
├── Wiki/              # 【可写】LLM 维护的知识页面
│   ├── Template.md    # Wiki 页面模板（含 YAML frontmatter 规范）
│   ├── Index.md       # 统一导航索引（分类+状态+关联矩阵+Dataview 查询）
│   ├── log.md         # 追加式操作日志（ingest/query/lint 时间线）
│   ├── Overview.md    # ⚠️ 已废弃 — 内容合并到 Index.md
│   ├── Links.md       # ⚠️ 已废弃 — 内容合并到 Index.md
│   ├── Concepts.md    # 核心概念
│   ├── Entities.md    # 实体定义
│   ├── Practice.md    # 实践记录
│   └── Resource.md    # 资源汇总
├── Prompt/            # LLM 工作流提示词模板
│   ├── Ingest.md      # 摄入流程：Raw → Wiki
│   ├── Query.md       # 查询流程：Wiki → 回答 → 沉淀回 Wiki
│   └── Lint.md        # 校验流程：Wiki 质量检查 + 前瞻性建议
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
- 更新后同步维护 `Index.md`
- **重要修改必须生成 diff 文件到 `Diff/` 目录，等待人类审核**

### 2. 知识查询（Wiki → 回答 → 沉淀）
关联提示词：`Prompt/Query.md`
- 基于已有 Wiki 页面回答用户问题，所有结论标注引用来源
- 判断回答是否值得沉淀回 Wiki（跨页面综合对比、补充未覆盖信息、可复用参考）
- 沉淀时优先更新已有页面，新建页面遵循 Template 模板
- 每次查询操作后追记 `Wiki/log.md`

### 3. 知识校验（Wiki 质量检查）
关联提示词：`Prompt/Lint.md`
- 检查引用来源完整性
- 检查页面关联合理性（无效链接、强制链接）
- 检查格式规范性（标题层级、标签）
- 检查内容一致性（同一概念在不同页面的释义）
- 检查重复或零散页面，提出合并建议
- 审查「待补充/疑问」标记，建议新素材或搜索方向
- 识别隐含但未展开的重要主题，提出新建页面建议
- 生成校验报告到 `Report/` 目录
- 每次 lint 操作后追记 `Wiki/log.md`

## Wiki 页面规范

### YAML Frontmatter
```yaml
---
title: 【页面主题】
status: draft/ready/review    # 状态标记
source_count: 【引用素材数量】
last_reviewed: 【最后审核日期，格式 YYYY-MM-DD】
sensitivity: internal/public  # 敏感级别
tags:                         # Dataview 查询用
  - 【技术领域，如 backend】
  - 【子分类，如 java】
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
| dataview | 基于 YAML frontmatter 的动态查询与索引 |

## 图片处理

- **剪藏**：使用 Obsidian Web Clipper 浏览器扩展将网页转为 markdown，保存到 `Clippings/`
- **图片本地化**：Settings → Files and links → "Attachment folder path" 设为固定目录（如 `Clippings/assets/`）；绑定快捷键（Ctrl+Shift+D）执行 "Download attachments for current file"
- **LLM 读取**：LLM 无法在单次读取中内联显示图片，需先读取 markdown 文本，再单独读取引用的图片文件获取视觉上下文

## 日志维护

`Wiki/log.md` 是追加式时间线日志，每次 ingest / query（含沉淀）/ lint 操作后必须追记一条：
- 格式：`## [YYYY-MM-DD] 操作类型 | 标题`
- 包含：涉及页面、影响范围、关联 diff/报告
- 可用 `grep "^## \[" Wiki/log.md | tail -5` 快速浏览最近活动

## 硬性规则

1. **Raw/ 目录只读** — 禁止修改、删除、重命名任何文件
2. **优先更新现有页面** — 除非没有相关主题，否则不新建页面
3. **所有内容必须引用原始素材** — 无来源不写入
4. **不确定内容标记「待补充/疑问」** — 禁止作为确定结论
5. **页面关联需合理** — 禁止强制链接无关页面
6. **更新 Wiki 后同步更新 `Index.md` 和追记 `log.md`**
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
