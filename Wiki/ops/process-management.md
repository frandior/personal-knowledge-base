---
title: Linux 后台进程管理
status: ready
aliases:
  - nohup
  - 后台进程
  - bg 命令
  - disown
  - shell 脚本执行
  - chmod
  - shebang
source: [[../raw/Utils/运维工具.md]]
tags:
  - domain/ops
  - concept/process
---

## 核心内容

### 后台运行

**运行前：** `nohup your_command &` — 忽略 HUP 信号，终端关闭后继续运行

**运行后：** `Ctrl+Z` 暂停 → `bg` 放入后台 → `disown -h %1` 切断终端关联

### sh 脚本执行

```shell
chmod +x 文件名        # 赋予执行权限
#!/bin/bash            # 脚本开头定义解释器（shebang）
sh 文件名              # 执行脚本
```

### 其他小技巧

- **history**：显示当前用户输入过的所有命令历史
- **Tab 补全**：输入部分文件名后按 Tab 自动补全（如 `vim park` + Tab → `vim park_sp-1.0.0.text`）

## 引用来源

- [[../raw/Utils/运维工具.md]]

## 关联笔记

- [[ops/pm2-basics]] — PM2 更专业的 Node.js 进程管理
- [[ops/nginx-basics]] — Nginx 服务管理也涉及进程启停

## 待补充/疑问

- systemd 服务单元（.service）编写规范
