---
title: Docker 数据卷
status: ready
aliases:
  - Docker volume
  - docker volume
  - 数据卷
  - 绑定挂载
  - bind mount
source: [[../raw/Back-end/Docker.md]]
tags:
  - domain/docker
  - concept/volume
---

## 核心内容

### 三种卷类型

| 类型 | 命令示例 | 管理方式 |
|------|---------|---------|
| 匿名卷 | `docker run -v /data` | Docker 自动管理 |
| 命名卷 | `docker run -v vol_name:/data` | `docker volume` 命令管理（推荐） |
| 绑定挂载 | `docker run -v /host/path:/data` | 宿主机目录直接映射 |

### Volume 管理命令
```shell
docker volume create my-vol    # 创建命名卷
docker volume ls               # 列出卷
docker volume inspect my-vol   # 查看详情
docker volume prune            # 清理无用卷
```

## 引用来源
- [[../raw/Back-end/Docker.md]]

## 关联笔记
- [[docker/docker-compose]]
- [[docker/dockerfile]]
- [[docker/docker-command]]
- [[elasticsearch/es-docker]]（ES 使用命名卷持久化数据）

## 待补充/疑问
- 卷驱动类型（local/nfs/云存储）
- 容器间数据共享模式
