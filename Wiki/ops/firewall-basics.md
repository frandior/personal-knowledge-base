---
title: 防火墙与端口管理
status: ready
aliases:
  - firewall
  - iptables
  - firewall-cmd
  - 防火墙
  - 端口管理
  - netstat
  - tasklist
  - Windows 端口
source: [[../raw/Utils/运维工具.md]]
tags:
  - domain/ops
  - concept/firewall
---

## 核心内容

### iptables（CentOS 6 及以下）

```shell
iptables -L -n -v                              # 查看开放端口
iptables -A INPUT -p tcp --dport 端口 -j ACCEPT # 开通端口
/etc/rc.d/init.d/iptables save                 # 保存规则
service iptables save
```

### firewall-cmd（CentOS 7+）

```shell
firewall-cmd --state                             # 查看状态
firewall-cmd --list-ports                        # 查看已注册端口
firewall-cmd --zone=public --add-port=端口/tcp --permanent   # 注册
firewall-cmd --zone=public --remove-port=端口/tcp --permanent # 关闭
firewall-cmd --query-port=端口/tcp               # 查询端口
firewall-cmd --reload                            # 重启
systemctl start firewalld                        # 启动防火墙
```

### Windows 端口与进程

```shell
netstat -ano                         # 查询所有端口
netstat -ano | findstr "端口号"       # 查询指定端口
tasklist | findstr "进程PID"          # 根据 PID 查进程名
taskkill /F /PID "进程PID"            # 根据 PID 杀进程
taskkill -f -t -im "进程名称"          # 根据名称杀进程
```

## 引用来源

- [[../raw/Utils/运维工具.md#防火墙-命令]]

## 关联笔记

- [[ops/nginx-basics]] — Nginx 端口监听涉及防火墙配置
- [[docker/docker-network]] — Docker 网络端口映射

## 待补充/疑问

- UFW（Ubuntu 默认防火墙）命令
