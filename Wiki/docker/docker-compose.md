---
title: Docker Compose 编排
status: ready
aliases:
  - Docker Compose
  - docker-compose
  - compose
  - docker compose
source: [[../raw/Back-end/Docker.md]]
tags:
  - domain/docker
  - concept/compose
---

## 核心内容

### 基础用法
```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "8080:80"
    volumes:
      - data:/data
    networks:
      - app-net

volumes:
  data:

networks:
  app-net:
    driver: bridge
```

### 常用命令

| 命令 | 说明 |
|------|------|
| `docker-compose up -d` | 后台启动所有服务 |
| `docker-compose down` | 停止并移除容器/网络 |
| `docker-compose logs -f` | 持续查看日志 |
| `docker-compose ps` | 查看服务状态 |

## 引用来源
- [[../raw/Back-end/Docker.md]]

## 关联笔记
- [[docker/dockerfile]]
- [[docker/docker-network]]
- [[docker/docker-volume]]
- [[docker/docker-command]]

## 待补充/疑问
- Compose 多环境配置（override 机制）
- depends_on 健康检查等待策略
