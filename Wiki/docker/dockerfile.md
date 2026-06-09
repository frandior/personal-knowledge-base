---
title: Dockerfile 构建
aliases:
  - Dockerfile
  - dockerfile
  - 镜像构建
  - 多阶段构建
  - Docker 部署
  - docker build
status: ready
source: [[../raw/Back-end/Docker.md]]
tags:
  - domain/docker
  - concept/build
---

## 核心内容

### 基础指令
```dockerfile
FROM eclipse-temurin:17-jre-alpine    # 基础镜像
COPY ./app.jar /tmp/app.jar           # 复制文件
EXPOSE 8090                           # 暴露端口
ENTRYPOINT java -jar /tmp/app.jar     # 启动命令
```

### 多阶段构建
```dockerfile
# Stage 1: 编译
FROM maven:3.8 AS builder
COPY . /app
RUN mvn package -DskipTests

# Stage 2: 运行（仅含 JRE，镜像更小）
FROM eclipse-temurin:17-jre-alpine
COPY --from=builder /app/target/*.jar /app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

### 私有仓库
- 基于 `registry:2` 镜像搭建
- 非 HTTPS 需配置 `insecure-registries`
- 推送流程：`docker tag` → `docker push`

### 常用镜像快速部署

| 镜像 | 端口 | 用途 |
|------|------|------|
| Elasticsearch 7.17.2 | 9200(HTTP) / 9300(集群) | 搜索引擎 |
| Kibana 7.17.2 | 5601 | ES 可视化 |
| registry:2 + joxit/docker-registry-ui | 5000 + 8080 | 私有仓库 |

## 引用来源
- [[../raw/Back-end/Docker.md]]

## 关联笔记
- [[docker/docker-compose]] — Compose 编排多容器部署
- [[docker/docker-volume]] — 数据持久化与挂载

## 待补充/疑问
- Dockerfile 最佳实践：分层缓存优化
