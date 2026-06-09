---
title: Crontab 定时任务
status: ready
aliases:
  - crontab
  - 定时任务
  - cron
  - cron job
  - 计划任务
source: [[../raw/Utils/运维工具.md#定时任务crontab]]
tags:
  - domain/ops
  - concept/scheduling
---

## 核心内容

Crontab 是 Linux 定时任务工具，按设定的时间周期自动执行命令或脚本。

**常用命令：**
```shell
crontab -l   # 列出当前用户定时任务
crontab -e   # 编辑定时任务
crontab -r   # 删除所有定时任务
```

**时间格式（5 个位置）：**

| 名称 | 分 | 时 | 天 | 月 | 周 |
|------|----|----|----|----|-----|
| 范围 | 0-59 | 0-23 | 1-31 | 1-12 | 0-6（0=周日） |

**运算符：**

| 符号 | 含义 | 示例 |
|------|------|------|
| `*` | 任意 | `0 5 * * 0` → 每周日 5:00 |
| `,` | 分隔 | `0,15,30,45 * * * *` → 每 15 分钟 |
| `-` | 范围 | `0 8-18 * * 1-5` → 工作日 8-18 点每小时 |
| `/` | 步长 | `*/5 * * * *` → 每 5 分钟 |

## 引用来源

- [[../raw/Utils/运维工具.md#定时任务crontab]]

## 关联笔记

- [[ops/process-management]] — 后台进程与脚本执行
- [[database/mysql-ops]] — MySQL 定时备份配合 crontab

## 待补充/疑问

- Crontab 环境变量问题（PATH 与交互式 shell 不同）
