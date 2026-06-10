---
title: ES Mapping 映射
status: ready
aliases:
  - ES Mapping
  - elasticsearch mapping
  - 映射
  - 字段映射
source: [[../raw/Back-end/Elasticsearch.md]]
tags:
  - domain/elasticsearch
  - concept/mapping
---


## 核心内容

### 常用字段类型

| 类型 | 说明 |
|------|------|
| text | 会分词，用于全文搜索 |
| keyword | 精确匹配，用于排序/聚合 |
| integer / long | 整型 |
| geo_point | 地理坐标（经纬度） |
| date | 日期类型 |

### Mapping 属性

| 属性 | 可选值 | 说明 |
|------|--------|------|
| type | text/keyword/integer/long/geo_point | 字段类型 |
| index | true/false | 是否创建索引 |
| analyzer | ik_smart/ik_max_word/standard | 分词器 |
| copy_to | 目标字段名 | 拷贝到目标字段实现统一搜索 |

## 引用来源
- [[../raw/Back-end/Elasticsearch.md]]

## 关联笔记
- [[elasticsearch/es-core-concept]]
- [[elasticsearch/es-ik]]
- [[elasticsearch/es-dsl]]

## 待补充/疑问
- 动态映射（Dynamic Mapping）控制
- Mapping 更新策略（不支持修改已创建字段类型）
