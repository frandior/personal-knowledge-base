---
title: Docker 网络模式
status: ready
aliases:
  - Docker network
  - docker network
  - bridge模式
  - host模式
  - overlay模式
source:
  - ../raw/Back-end/Docker.md
tags:
  - domain/docker
  - concept/network
---

## 核心内容

### 网络模式对比

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| bridge | 默认，容器间通过虚拟网桥通信 | 单机多容器 |
| host | 容器直接使用宿主机网络栈 | 性能敏感场景 |
| overlay | 跨主机容器通信（Swarm） | 多机集群 |

### 常用操作
```shell
# 创建网络
docker network create --driver bridge my-net

# 容器指定网络
docker run --network my-net --name app nginx

# 查看网络详情
docker network inspect my-net
```

## 引用来源
- [[../raw/Back-end/Docker.md]]

## 关联笔记
- [[docker/docker-compose]]
- [[docker/docker-command]]
- [[elasticsearch/es-docker]]（ES 多节点网络配置）

## 待补充/疑问
- overlay 网络的跨主机通信原理
- 网络策略与安全隔离
