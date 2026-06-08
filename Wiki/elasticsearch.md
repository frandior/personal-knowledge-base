---
title: Elasticsearch
status: draft
owners: 个人知识库
source_count: 1
last_reviewed: 2026-06-08
sensitivity: internal
tags:
  - devops
  - search
---

## 摘要
Elasticsearch 是分布式全文搜索引擎，基于 Lucene 构建。核心概念：Index（索引库）、Document（文档）、Field（字段）、Mapping（映射）、DSL（查询语言）。

## 核心内容

### 核心概念
| 概念 | 说明 |
|------|------|
| Index | 文档的集合，类比数据库的 Table |
| Document | JSON 格式数据，类比行 |
| Field | 文档中的字段 |
| Mapping | 字段类型约束定义 |
| DSL | 基于 JSON 的查询语法 |

### 倒排索引原理
| 词条 | 文档ID |
|------|--------|
| 苹果 | 1,2,3 |
| 手机 | 2,3,4 |

将文档内容分词后，建立「词条 → 文档ID」的映射，实现快速全文检索。

### Mapping 常用属性
| 属性 | 取值 | 说明 |
|------|------|------|
| type | text/keyword/integer/long/geo_point | text 会分词，keyword 精确匹配 |
| index | true/false | 是否创建索引 |
| analyzer | ik_smart/ik_max_word | 中文分词器，smart 最少切分，max_word 最细切分 |
| copy_to | 字段名 | 将当前字段值拷贝到目标字段（统一搜索） |

### Docker 部署（单节点）
```shell
docker run -d --name es \
  -e "ES_JAVA_OPTS=-Xms512m -Xmx512m" \
  -e "discovery.type=single-node" \
  -v es-data:/usr/share/elasticsearch/data \
  -v es-plugins:/usr/share/elasticsearch/plugins \
  -p 9200:9200 -p 9300:9300 \
  elasticsearch:7.17.2
```

### IK 分词器
- 安装后支持 `ik_smart` 和 `ik_max_word` 两种模式
- 扩展词典 `ext.dic`：添加自定义词汇
- 停用词词典 `stopword.dic`：过滤敏感/无意义词汇

## 引用来源
- [[../raw/Back-end/Elasticsearch.md]]

## 关联页面
- [[docker]]
- [[spring]]

## 待补充/疑问
- DSL 复杂查询语法（bool、must、should、filter、aggregation）
- 集群部署、分片与副本策略
- Spring Data Elasticsearch 集成
