---
title: MySQL 运维命令速查
aliases:
  - MySQL 运维
  - mysqld
  - mysql 启动
  - mysql 备份
  - mysqlbinlog
status: ready
source: [[../raw/Back-end/SQL.md]]
tags:
  - domain/database
  - concept/ops
---

## 核心内容

**启动与状态管理：**
```shell
systemctl start mysqld        # 启动
systemctl status mysqld       # 查看状态
systemctl enable mysqld       # 开机自启
```

**初始密码获取：**
```shell
grep "password" /var/log/mysqld.log
```

**远程连接：**
```shell
mysql -h 域名 -P 3306 -u root -p
```

**备份与导入：**
```shell
mysqldump -u用户名 -p密码 库名 > backup.sql   # 备份
source backup.sql                              # 导入（MySQL 命令行内）
```

**查看二进制日志：**
```shell
mysqlbinlog -v binlog.000001
```

## 引用来源
- [[../raw/Back-end/SQL.md]]

## 关联笔记
- [[database/mysql-index-optimize]] — 索引优化配合运维分析慢查询
- [[database/innodb-btree]] — 理解 B+ 树结构帮助诊断索引问题

## 待补充/疑问
- 主从复制配置步骤
- 慢查询日志分析实践
