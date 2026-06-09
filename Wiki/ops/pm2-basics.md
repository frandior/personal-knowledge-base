---
title: PM2 进程管理
status: ready
aliases:
  - PM2
  - pm2 命令
  - pm2 start
  - pm2 list
  - pm2 monit
  - pm2 startup
  - Node.js 进程管理
source: [[../raw/Utils/运维工具.md#pm2-命令]]
tags:
  - domain/ops
  - concept/pm2
---

## 核心内容

PM2 是 Node.js 的进程管理工具，自带负载均衡、自动重启和监控能力。

**启动与管理：**
```shell
pm2 start npm run start                      # 启动
pm2 start npm --name "nuxt" -- run start     # 启动并命名
pm2 start npm run start --watch              # 文件变化自动重启
```

**监控与列表：**
```shell
pm2 list    # 列表所有应用
pm2 monit   # CPU/内存占用监控
```

**停止与删除：**
```shell
pm2 stop all       # 停止全部
pm2 stop 0         # 停止指定 ID
pm2 restart all    # 重启全部
pm2 delete all     # 关闭并删除全部
pm2 delete 0       # 删除指定 ID
```

**持久化：**
```shell
pm2 save        # 保存当前应用列表
pm2 resurrect   # 重新加载保存的列表
pm2 startup     # 开机自动重启
```

## 引用来源

- [[../raw/Utils/运维工具.md#pm2-命令]]

## 关联笔记

- [[ops/process-management]] — Linux 后台进程管理基础
- [[ops/nginx-basics]] — 另一常用服务管理工具

## 待补充/疑问

- PM2 集群模式与负载均衡配置
