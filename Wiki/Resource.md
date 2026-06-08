---
title: 资源与工具参考
status: draft
owners: 个人知识库
source_count: 2
last_reviewed: 2026-06-08
sensitivity: internal
tags:
  - backend
  - tools
---

## 摘要
开发工具链和环境配置速查，包含 IDEA 插件、MySQL 运维命令、Maven 坐标速查。

## 核心内容

### IDEA 插件
| 插件 | 用途 |
|------|------|
| MybatisX | Mapper 与 XML 跳转映射 |
| Lombok | Getter/Setter 自动生成 |

### MySQL 运维命令速查
```shell
# 启动与状态
systemctl start mysqld
systemctl status mysqld
systemctl enable mysqld  # 开机自启

# 获取初始密码
grep "password" /var/log/mysqld.log

# 远程连接
mysql -h 域名 -P 3306 -u root -p

# 备份
mysqldump -u用户名 -p密码 库名 > backup.sql

# 导入
source backup.sql

# 查看二进制日志
mysqlbinlog -v binlog.000001
```

### Maven 关键依赖坐标
| 功能             | 坐标                                                        |
| -------------- | --------------------------------------------------------- |
| MyBatis-Plus   | `com.baomidou:mybatis-plus-boot-starter:3.4.3.4`          |
| Druid 连接池      | `com.alibaba:druid:1.2.6`                                 |
| AMQP（RabbitMQ） | `org.springframework.boot:spring-boot-starter-amqp`       |
| Redis          | `org.springframework.boot:spring-boot-starter-data-redis` |
| Spring Cache   | `org.springframework.boot:spring-boot-starter-cache`      |
| Jackson JSON   | `com.fasterxml.jackson.core:jackson-databind:2.9.0`       |

### Docker 镜像快速部署
- **Elasticsearch 7.17.2**：9200(HTTP) / 9300(集群)
- **Kibana 7.17.2**：5601
- **私有仓库**：`registry:2`（5000）+ `joxit/docker-registry-ui`（8080）

## 引用来源
- [[../raw/Back-end/Docker.md]]
- [[../raw/Back-end/SQL.md]]

## 关联页面
- [[docker]]
- [[database]]

## 待补充/疑问
- CI 工具链（Jenkins/GitLab CI）
- 监控工具链（Prometheus/Grafana）
