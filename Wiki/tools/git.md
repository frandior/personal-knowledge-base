---
title: Git 版本控制
aliases:
  - Git
  - 版本控制
  - 分支
  - merge
  - worktree
  - stash
status: ready
source: [[../raw/Utils/Git.md]]
tags:
  - domain/tools
  - concept/git
---

## 核心内容

### 基本工作流
```
git init / clone → git add → git commit → git push/pull
```

| 命令 | 作用 |
|------|------|
| `git clone <url> [dir]` | 克隆仓库；`.` 表示不创建子目录 |
| `git add .` / `git add <file>` | 暂存所有/指定文件 |
| `git commit -m "msg"` | 提交暂存区改动 |
| `git commit -am "msg"` | `add .` + `commit -m` 二合一（仅已跟踪文件） |
| `git reset HEAD` / `git reset HEAD <file>` | 取消全部/指定暂存 |
| `git stash` / `git stash pop` | 暂存/恢复工作区改动 |

### 分支管理
| 命令 | 作用 |
|------|------|
| `git branch` / `git branch -d <name>` | 查看/删除分支 |
| `git checkout -b <name>` / `git switch -c <name>` | 创建并切换分支 |
| `git merge <branch>` | 合并指定分支到当前分支 |
| `git branch -vv` | 查看分支与远程的绑定关系 |

### 远程仓库
```bash
git remote -v                    # 查看远程仓库 URL
git remote add <alias> <url>     # 添加远程仓库
git fetch <remote>               # 更新远程数据（不合并）
git branch --set-upstream-to=<remote>/<branch>  # 绑定远程分支
```

### Push 策略（`push.default`）
| 策略 | 行为 |
|------|------|
| `simple`（默认） | push 到同名 upstream 分支，名称不同则拒绝 |
| `upstream` | push 到 upstream 分支（允许不同名） |
| `current` | push 到远程同名分支，不存在则创建 |
| `matching` | push 所有两端同名的分支 |
| `nothing` | 禁止 push，除非显式指定目标 |

> 多仓库场景下分支重命名后 push/pull 会失败，需切换为 `upstream` 模式。

### Git Worktree
| 命令 | 说明 |
|------|------|
| `git worktree add <path> <branch>` | 基于已有分支创建工作区 |
| `git worktree list` | 查看所有工作区 |
| `git worktree remove <path>` | 删除工作区（`-f` 强制） |
| `git worktree prune` | 清理无效 worktree 记录 |

### 日志筛选
```bash
git log --oneline --graph --reverse
git log --author=<name> --since=<date> --before=<date>
git log --no-merges   # 隐藏合并提交
```

## 引用来源
- [[../raw/Utils/Git.md]]

## 关联笔记
- [[tools/intellij]] — IDEA 内置 Git 可视化操作
- [[tools/claude-code]] — Claude Code 的 `claude commit` 命令生成 Git 提交信息

## 待补充/疑问
- Git rebase 与 merge 的对比和使用场景
- Git flow / GitHub flow 工作流
- `.gitignore` 最佳实践
- `git reflog` 和 `git reset --hard` 的恢复技巧
