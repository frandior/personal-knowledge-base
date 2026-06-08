---
title: 实践技巧
status: ready
owners: 个人知识库
source_count: 4
last_reviewed: 2026-06-08
sensitivity: internal
tags:
  - backend
  - devops
---

## 摘要
开发实践中的经验技巧汇总，包含 Spring Boot 项目部署、IDEA 效率配置、常见陷阱与解决方案。

## 核心内容

### Spring Boot 部署流程
1. Maven：`clean` → 跳过 test → `package`
2. 找到 target 目录下的 jar 包
3. 上传服务器：`nohup java -jar 包名 > server.log 2>&1 &`
4. 查看进程：`ps -ef | grep "java -jar"`
5. 停止服务：`kill -9 <pid>`

### 配置属性优先级（从高到低）
命令行参数 → jar 包外 `config/application.yaml` → jar 包外 `application.yaml` → jar 包内 `config/` → jar 包内根目录

### 临时属性覆盖
```shell
java -jar springboot.jar --server.port=80
```
多属性空格分割，支持在 main 方法中通过 `args` 获取。

### 数据库操作实践
- **批量插入**：手动开启事务 + 批量 insert values，500-1000 条一批
- **大数据分页优化**：使用覆盖索引+子查询代替直接 offset-limit，避免大量回表
- **更新时锁升级陷阱**：UPDATE 语句必须走索引，否则行锁升级为表锁

### Index 优化速查
- 区分度测试：`select count(distinct col)/count(*) from table`；区分度越高索引效果越好
- 联合索引排序：`create index idx on t(a asc, b desc)` 支持 `order by a asc, b desc`
- EXPLAIN 关键字段：`type` 看扫描方式，`extra` 看是否 `Using filesort`/`Using temporary`

## 引用来源
- [[../raw/Back-end/Springboot.md]]
- [[../raw/Back-end/SQL.md]]
- [[../raw/Back-end/Mybatis.md]]
- [[../raw/Back-end/Yudao Cloud.md]]

## 关联页面
- [[spring]]
- [[database]]
- [[mybatis]]
- [[testing]]

## 待补充/疑问
- CI/CD 完整流水线配置
- 线上故障排查脚本集合
