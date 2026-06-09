---
title: IK 中文分词器
status: ready
aliases:
  - IK分词器
  - IK Analyzer
  - ik_smart
  - ik_max_word
source:
  - ../raw/Back-end/Elasticsearch.md
tags:
  - domain/elasticsearch
  - concept/ik
---


## 核心内容

### 分词模式

| 模式 | 说明 |
|------|------|
| `ik_smart` | 最少切分，粗粒度 |
| `ik_max_word` | 最细切分，细粒度 |

### 自定义词典
- **扩展词典** `ext.dic`：添加业务专有词汇
- **停用词词典** `stopword.dic`：过滤敏感/无意义词汇

### 安装方式
```shell
# 进入 ES 容器安装
docker exec -it es ./bin/elasticsearch-plugin install \
  https://github.com/medcl/elasticsearch-analysis-ik/releases/...
# 或提前放入 plugins 卷目录后重启
```

## 引用来源
- [[../raw/Back-end/Elasticsearch.md]]

## 关联笔记
- [[elasticsearch/es-docker]]
- [[elasticsearch/es-mapping]]
- [[elasticsearch/es-inverted-index]]

## 待补充/疑问
- 自定义词典热更新
- 其他分词器对比（pinyin、icu）
