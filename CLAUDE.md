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
│   ├── _template.md           # 原子笔记模板（aliases + 精简 frontmatter）
│   ├── Index.md               # 关键词映射表 + MOC 导航
│   ├── log.md                 # 操作日志
│   │
│   ├── java/                  # Java 领域
│   │   ├── _moc.md            # MOC 枢纽
│   │   ├── jvm-memory.md      # 原子笔记
│   │   └── ...
│   ├── spring/                # Spring 领域
│   │   ├── _moc.md
│   │   └── ...
│   ├── database/              # 数据库领域
│   │   ├── _moc.md
│   │   └── ...
│   ├── architecture/          # 架构领域
│   │   ├── _moc.md
│   │   └── ...
│   ├── docker/                # Docker 领域
│   │   ├── _moc.md
│   │   └── ...
│   ├── elasticsearch/         # ES 领域
│   │   ├── _moc.md
│   │   └── ...
│   ├── message-queue/         # MQ 领域
│   │   ├── _moc.md
│   │   └── ...
│   ├── mybatis/               # MyBatis 领域
│   │   ├── _moc.md
│   │   └── ...
│   ├── testing/               # 测试领域
│   │   ├── _moc.md
│   │   └── ...
│   ├── yudao/                 # Yudao 领域
│   │   ├── _moc.md
│   │   └── ...
│   ├── practice/              # 实践技巧汇总（单页）
│   └── resource/              # 资源工具汇总（单页）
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

## Agent 自动路由（工作流选择）

Agent 在收到用户消息后，按以下规则自动匹配并加载对应工作流：

| 匹配模式 | 触发词/条件 | 加载工作流 | 详细流程 |
|---------|------------|-----------|---------|
| **摄入模式** | 以「摄入」「Ingest」开头，或要求处理 Raw/ 文件 | `Prompt/Ingest.md` | Raw → Wiki + Diff + Index → log |
| **查询模式** | 以 `？` `?` 结尾，或含「怎么」「什么是」「如何」「对比」「解释」 | `Prompt/Query.md` | Index → Wiki → 回答 → 判断沉淀 |
| **校验模式** | 含「校验」「Lint」「质量检查」 | `Prompt/Lint.md` | 全量 Wiki 审计 → Report → log |
| **会话启动** | 新会话开始（无特定指令） | 读取 `Wiki/log.md` 最近 5 条 + `Wiki/Index.md` 了解当前状态 | 被动等待用户指令 |

### Agent 导航路径（内部执行顺序）

```
用户消息
  │
  ├─ 1. 匹配自动路由规则 → 确定工作流
  │
  ├─ 2. 读取对应的 Prompt/ 模板（获取执行细则）
  │
  ├─ 3. 读取 Wiki/Index.md（定位相关页面）
  │     ├─ Wiki 有匹配 → 读 Wiki 页面全文
  │     └─ Wiki 无匹配 → 回退搜索 Raw/  + Raw/Index.md
  │
  ├─ 4. 执行工作流核心逻辑
  │     ├─ Ingest: 读取素材 → 提炼 → 写 Wiki → 生成 Diff
  │     ├─ Query: 定位页面 → 引用回答 → 判断沉淀
  │     └─ Lint: 审计 5 维度 → 生成 Report → 前瞻建议
  │
  └─ 5. 收尾（所有工作流通用）
        ├─ 更新 Wiki/Index.md（如有 Wiki 变更）
        └─ 追记 Wiki/log.md
```

### 路由示例

| 用户输入 | Agent 判断 | 执行动作 |
|---------|-----------|---------|
| "摄入 Back-end 下新文件" | 匹配「摄入模式」 | 读 Ingest.md → 找 Raw 新文件 → 更新 Wiki |
| "Nacos 和 Consul 有什么区别？" | 匹配「查询模式」 | 读 Index → 读 spring.md → 引用回答 |
| "检查一下 Wiki 有没有死链" | 匹配「校验模式」 | 读 Lint.md → 全量检查 → 生成 Report |
| "帮我看看最近做了什么" | 无直接匹配 → 默认行为 | 读 log.md 最近条目 + Index.md 状态概览 |

## Wiki 页面规范

### YAML Frontmatter
```yaml
---
title: 概念名称
aliases:            # 必填：关键词别名，提升 LLM 匹配精度
  - 同义词
  - 英文名
  - 相关术语
status: draft       # draft | ready | review
source: [[../raw/xxx/xxx.md#章节]]  # 只保留主要来源
tags:
  - domain/领域名
  - concept/概念分类
---
```

### 页面结构
| 区块 | 说明 |
|------|------|
| 核心内容 | 15-30 行，聚焦单一概念，密集链接到其他原子笔记 |
| 引用来源 | 列出主要引用路径，`../raw/xxx/xxx.md` |
| 关联笔记 | Obsidian 链接格式，每条附带 1 句说明 |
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
