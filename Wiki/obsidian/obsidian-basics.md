---
title: Obsidian 基础
aliases:
  - Obsidian
  - Obsidian 环境搭建
  - Obsidian 插件
  - Web Clipper
  - Obsidian Web Clipper
  - Obsidian setup
status: draft
source: [[../raw/Utils/Obsidian.md]]
tags:
  - domain/obsidian
  - concept/basics
---

## 核心内容

Obsidian 是个人知识库工具，以本地 Markdown 文件作为 Vault，实现纯文本便携与长期可访问。

### 环境搭建
官网下载 → 准备 Git 仓库（GitHub/Gitee 用于多端同步）→ 创建空文件夹 → Obsidian 打开为 Vault。

### 仓库结构
采用 `Raw/`（原始素材）→ `Wiki/`（原子笔记）→ `Prompt/`（LLM 流程定义）三层架构，详见 [[README]]。

### 插件生态
- **obsidian-git**：版本控制与多端同步（MacOS/Windows/Android/iOS）
- **Claudian**：Claude Code GUI，AI 自动化笔记整理
- **DataView**：将 YAML frontmatter 视为数据，支持类 SQL 动态查询
- **Advanced Tables**：Markdown 表格编辑增强
- **Local REST API + MCP**：操作工作区的本地 API 接口
- **Native MCP**：对外提供知识查询的 MCP 工具

### 网页剪藏
配合 **Obsidian Web Clipper** 浏览器扩展将网页转为 Markdown，存入 `Clippings/` 目录后统一处理图片附件。

### 理论基础
设计受 [[Zettelkasten（原子笔记法）]] 和 [LLM Wiki（Karpathy）](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 启发。

## 引用来源
- [[../raw/Utils/Obsidian.md]]

## 关联笔记
- [[obsidian/_moc]] — Obsidian 领域入口
- [[../Prompt/Ingest]] — 摄入流程，与仓库三层架构对应
- [[../README]] — 仓库完整架构说明

## 待补充/疑问
- Claudian 插件具体功能与配置需进一步展开
- Native MCP 对外接口细节待补充
