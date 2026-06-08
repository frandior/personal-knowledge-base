---
title: 页面关联索引
status: ready
owners: 个人知识库
last_reviewed: 2026-06-08
sensitivity: internal
---

## 摘要
Wiki 页面之间的关联关系图，记录每个页面的入链和出链，便于验证链接合理性和发现孤立页面。

## 关联矩阵

| 页面 | 关联页面（出链） |
|------|-----------------|
| [[java-core]] | spring, mybatis, database |
| [[spring]] | java-core, database, message-queue |
| [[mybatis]] | spring, database, entities |
| [[database]] | spring, mybatis, practice, resource |
| [[message-queue]] | spring |
| [[docker]] | elasticsearch, resource |
| [[elasticsearch]] | docker, spring |
| [[architecture]] | spring, docker |
| [[testing]] | 暂无 |
| [[yudao]] | mybatis, spring |
| [[entities]] | mybatis, spring |
| [[practice]] | spring, database, mybatis |
| [[resource]] | docker, database |

## 孤立页面检查
- [[testing]]：暂无关联页面，后续需补充

## 引用来源
- 自动生成自各 Wiki 页面的「关联页面」区块

## 待补充/疑问
- 前端相关页面创建后需补充此矩阵
