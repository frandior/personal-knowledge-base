---
title: Docker 常用命令
status: ready
aliases:
  - docker命令
  - docker command
  - docker 命令速查
source:
  - ../raw/Back-end/Docker.md
tags:
  - domain/docker
  - concept/command
---

## 核心内容

### 容器生命周期

| 命令 | 说明 |
|------|------|
| `docker run --name xx -p 8080:80 -v data:/data -d image` | 创建并启动容器 |
| `docker exec -it xx bash` | 进入容器交互终端 |
| `docker stop xx && docker rm xx` | 停止并删除容器 |
| `docker logs xx -f` | 持续查看日志 |

### 镜像管理

| 命令 | 说明 |
|------|------|
| `docker build -t name:tag .` | 构建镜像 |
| `docker images` | 查看本地镜像 |
| `docker rmi image-id` | 删除镜像 |
| `docker tag src dest` | 标记镜像 |

## 引用来源
- [[../raw/Back-end/Docker.md]]

## 关联笔记
- [[docker/dockerfile]]
- [[docker/docker-compose]]
- [[docker/docker-volume]]
- [[docker/docker-network]]

## 待补充/疑问
- docker system prune 清理策略
- docker stats 资源监控解读
