---
title: ES 核心概念
status: ready
aliases:
  - ES核心概念
  - elasticsearch概念
  - Index
  - Document
  - Mapping概念
  - DSL概念
source:
  - ../raw/Back-end/Elasticsearch.md
tags:
  - domain/elasticsearch
  - concept/core-concept
---


## 核心内容

### 概念对照表

| ES 概念 | 类比数据库 | 说明 |
|---------|-----------|------|
| Index | Table（表） | 文档的集合 |
| Document | Row（行） | JSON 格式数据 |
| Field | Column（列） | 文档中的字段 |
| Mapping | Schema（约束） | 字段类型定义 |
| DSL | SQL | 基于 JSON 的查询语法 |

### 核心特点
- 基于 Lucene 构建，提供 RESTful API
- 天然分布式，支持水平扩展
- 近实时搜索（NRT）

## 引用来源
- [[../raw/Back-end/Elasticsearch.md]]

## 关联笔记
- [[elasticsearch/es-inverted-index]]
- [[elasticsearch/es-mapping]]
- [[elasticsearch/es-dsl]]

## 待补充/疑问
- ES 各版本差异（7.x vs 8.x）
- RESTful API 端点速查
