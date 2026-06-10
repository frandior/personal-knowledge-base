---
title: ES Docker 部署
status: ready
aliases:
  - ES部署
  - elasticsearch docker
  - ES Docker
  - 单节点ES
source: [[../raw/Back-end/Elasticsearch.md]]
tags:
  - domain/elasticsearch
  - concept/deployment
---


## 核心内容

### 启动命令
```shell
docker run -d --name es \
  -e "ES_JAVA_OPTS=-Xms512m -Xmx512m" \
  -e "discovery.type=single-node" \
  -v es-data:/usr/share/elasticsearch/data \
  -v es-plugins:/usr/share/elasticsearch/plugins \
  -p 9200:9200 -p 9300:9300 \
  elasticsearch:7.17.2
```

### 参数说明

| 参数 | 说明 |
|------|------|
| `ES_JAVA_OPTS` | JVM 堆内存限制 |
| `discovery.type=single-node` | 单节点模式，跳过集群发现 |
| `es-data` | 命名卷持久化数据 |
| `es-plugins` | 命名卷持久化插件 |

## 引用来源
- [[../raw/Back-end/Elasticsearch.md]]

## 关联笔记
- [[docker/_moc]]
- [[docker/docker-volume]]
- [[elasticsearch/es-ik]]
- [[docker/docker-command]]

## 待补充/疑问
- 多节点集群 docker-compose 配置
- ES 安全配置（X-Pack）
