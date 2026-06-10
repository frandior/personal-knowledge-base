---
title: vi/vim 编辑器基础
status: ready
aliases:
  - vim
  - vi
  - vim 命令
  - vi 保存退出
  - vim 搜索
source: [[../raw/Utils/运维工具.md#编辑器vivim]]
tags:
  - domain/ops
  - concept/editor
---

## 核心内容

vi/vim 是 Linux 最常用的终端文本编辑器，三种核心模式：普通模式 → 插入模式 → 末行模式。

**打开文件：** `vi 文件名` 或 `vim 文件名`

**插入模式（编辑）：** 按 `i` 进入，按 `Esc` 返回普通模式

**搜索：** 普通模式下按 `/` 进入搜索，输入关键词后 `Enter` 跳转，`n` 下一个，`Shift+n` 上一个

**保存/退出（末行模式，Esc 后输入）：**

| 命令 | 作用 |
|------|------|
| `:w` | 保存 |
| `:q` | 退出 |
| `:wq` | 保存并退出 |
| `:q!` | 强制退出（不保存） |
| `:w!` / `:wq!` | 强制保存 / 强制保存退出 |

## 引用来源

- [[../raw/Utils/运维工具.md#编辑器vivim]]

## 关联笔记

- [[ops/file-operations]] — 配合 vim 进行文件创建与编辑
- [[ops/process-management]] — 编写和编辑 shell 脚本
- [[ops/_moc]] — 运维工具全貌

## 待补充/疑问

