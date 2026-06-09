---
title: ES DSL 查询语法
status: draft
aliases:
  - ES DSL
  - elasticsearch DSL
  - Query DSL
  - ES查询语法
source:
  - ../raw/Back-end/Elasticsearch.md
tags:
  - domain/elasticsearch
  - concept/dsl
---


## 核心内容

### 基本查询结构
```json
{
  "query": {
    "match": { "field": "value" }
  }
}
```

### 常用查询类型

| 查询 | 说明 |
|------|------|
| `match` | 全文匹配（分词后匹配） |
| `term` | 精确匹配（keyword 字段） |
| `bool` | 复合查询（must/should/filter） |
| `range` | 范围查询 |

## 引用来源
- [[../raw/Back-end/Elasticsearch.md]]

## 关联笔记
- [[elasticsearch/es-core-concept]]
- [[elasticsearch/es-mapping]]
- [[elasticsearch/es-inverted-index]]

## 待补充/疑问
- bool 查询中 must/should/filter 的区别
- 聚合（Aggregation）语法
- 高亮查询（Highlight）
