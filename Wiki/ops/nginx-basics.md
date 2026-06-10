---
title: Nginx 管理命令
status: ready
aliases:
  - nginx
  - nginx 命令
  - nginx 启动
  - nginx 重启
  - systemd nginx
source: [[../raw/Utils/运维工具.md#nginx-命令]]
tags:
  - domain/ops
  - concept/nginx
---

## 核心内容

**配置文件路径：** `/usr/local/nginx/conf/nginx.conf`

**管理命令（sbin 目录下）：**
```shell
./nginx            # 启动
./nginx -s stop    # 停止
./nginx -s quit    # 退出
./nginx -s reload  # 重启
```

**systemd 开机自启**：创建 `/etc/systemd/system/nginx.service`：

```
[Unit]
Description=nginx service
After=network.target

[Service]
Type=forking
ExecStart=/usr/local/nginx/sbin/nginx
ExecReload=/usr/local/nginx/sbin/nginx -s reload
ExecStop=/usr/local/nginx/sbin/nginx -s quit
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

**自启管理：**
```shell
systemctl enable nginx          # 设置开机自启
systemctl start nginx.service   # 启动服务
systemctl status nginx.service  # 查看状态
```

## 引用来源

- [[../raw/Utils/运维工具.md#nginx-命令]]

## 关联笔记

- [[ops/process-management]] — 后台进程管理与 nohup
- [[ops/firewall-basics]] — Nginx 端口监听需配合防火墙配置
- [[ops/_moc]] — 运维工具全貌

## 待补充/疑问

- HTTPS 证书配置与自动续期
