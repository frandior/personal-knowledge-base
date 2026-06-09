---
title: Linux 文件与目录操作
status: ready
aliases:
  - mkdir
  - rm
  - mv
  - cp
  - tar
  - rsync
  - 文件操作
  - Linux 文件管理
  - tail
source: [[../raw/Utils/运维工具.md]]
tags:
  - domain/ops
  - concept/file-operations
---

## 核心内容

### 目录与文件管理

```shell
mkdir -p 父/子                       # 创建多层目录
touch test.txt                       # 创建空文件
rm 文件1 文件2                        # 删除多个文件
rm -r 文件夹                          # 递归删除目录
rm -f 文件                            # 强制删除
mv a.txt /tmp                        # 移动文件
mv /tmp/a.txt aaa.txt                # 移动并改名
mv f1.txt f2.txt /tmp                # 移动多个文件
cp a.txt /tmp                        # 复制
cp -r 目录 /tmp                       # 复制目录
```

### 查看文件尾部

```shell
tail -n 5 文件名       # 显示最后 5 行
tail -f 文件名         # 持续监控日志更新
tail -n +20 文件名     # 从第 20 行开始显示
```

### tar 压缩/解压

```shell
tar -czvf 包名.tar.gz 文件/目录     # gzip 压缩
tar -cjvf 包名.tar.bz2 文件/目录    # bzip2 压缩
tar -xzvf 包名.tar.gz [目录]        # 解压
tar -tzvf 包名.tar.gz               # 查看内容
```

### rsync 远程同步

```shell
rsync -av --exclude '文件' user@ip:远程目录 本地目录
```

## 引用来源

- [[../raw/Utils/运维工具.md]]

## 关联笔记

- [[ops/vim-basics]] — 配合 vim 编辑文件内容
- [[database/mysql-ops]] — MySQL 备份文件的压缩传输

## 待补充/疑问

