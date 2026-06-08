---
title: Docker 容器技术
status: ready
owners: 个人知识库
source_count: 1
last_reviewed: 2026-06-08
sensitivity: internal
tags:
  - devops
  - container
---

## 摘要
Docker 容器技术的基础操作速查，包含安装、常用命令、数据卷、Dockerfile 构建和 DockerCompose 编排。

## 核心内容

### 常用命令速查
| 命令                                                       | 说明                        |
| -------------------------------------------------------- | ------------------------- |
| `docker run --name xx -p 8080:80 -v data:/data -d image` | 创建并启动容器（命名、端口映射、数据卷、后台运行） |
| `docker exec -it xx bash`                                | 进入容器交互终端                  |
| `docker build -t name:tag .`                             | 构建镜像                      |
| `docker logs xx -f`                                      | 持续查看日志                    |
| `docker-compose up -d`                                   | 后台启动 compose 编排服务         |

### 数据卷
- **匿名卷**：`docker run -v /data`（自动管理）
- **命名卷**：`docker run -v vol_name:/data`（推荐，`docker volume` 管理）
- **绑定挂载**：`docker run -v /host/path:/data`（宿主机目录直接映射）

### Dockerfile 基础指令
```dockerfile
FROM eclipse-temurin:17-jre-alpine    # 基础镜像
COPY ./app.jar /tmp/app.jar           # 复制文件
EXPOSE 8090                           # 暴露端口
ENTRYPOINT java -jar /tmp/app.jar     # 启动命令
```

### 私有仓库
- 基于 `registry:2` 镜像搭建
- 非 HTTPS 需要配置 `insecure-registries`
- 推送：`docker tag` → `docker push`

## 引用来源
- [[../raw/Back-end/Docker.md]]

## 关联页面
- [[elasticsearch]]（ES 使用 Docker 部署）
- [[resource]]（Docker 镜像快速部署参考）

## 待补充/疑问
- Docker 网络模式（bridge/host/overlay）详解
- 多阶段构建优化镜像大小
