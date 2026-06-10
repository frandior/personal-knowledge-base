---
title: ES 倒排索引原理
status: ready
aliases:
  - 倒排索引
  - inverted index
  - 全文检索原理
source: [[../raw/Back-end/Elasticsearch.md]]
tags:
  - domain/elasticsearch
  - concept/inverted-index
---


## 核心内容

### 原理示意

| 词条（Term） | 文档ID列表 |
|-------------|-----------|
| 苹果 | 1, 2, 3 |
| 手机 | 2, 3, 4 |
| 电脑 | 1, 4 |

建立「词条 → 文档ID」的映射，检索时直接定位到包含该词的文档集合。

### 流程
1. **文档处理**：对每个文档内容进行分词
2. **词典构建**：将分词结果去重，形成词典
3. **倒排列表**：记录每个词条出现的位置和频率
4. **查询匹配**：用户输入 → 分词 → 查词典 → 返回文档

## 引用来源
- [[../raw/Back-end/Elasticsearch.md]]

## 关联笔记
- [[elasticsearch/es-core-concept]]
- [[elasticsearch/es-dsl]]
- [[elasticsearch/es-ik]]（分词器如何影响词条建立）

## 待补充/疑问
- TF-IDF 与 BM25 评分算法
- 正排索引（doc_values）与倒排索引配合
