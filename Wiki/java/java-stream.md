---
title: Java Stream API
aliases:
  - 流式编程
  - 函数式数据处理
  - Stream
status: ready
source: [[../raw/Back-end/Java.md#Stream]]
tags:
  - domain/java
  - concept/functional
---

## 核心内容

**Stream 三步骤：** 创建 → 中间操作 → 终止操作

**创建：** `collection.stream()` / `Arrays.stream(arr)` / `Stream.of(...)` / `Stream.iterate()`

**中间操作（惰性求值）：**
- filter(Predicate) — 过滤
- map(Function) — 映射转换
- flatMap — 扁平化嵌套集合
- distinct / sorted / peek / limit / skip

**终止操作（触发执行）：**
- collect(Collectors.toList()) — 收集
- forEach — 遍历
- reduce — 归约
- anyMatch / allMatch / noneMatch — 匹配
- findFirst / findAny

**并行流：** `parallelStream()` 底层 ForkJoinPool，适合 CPU 密集、数据量大的场景

## 引用来源
- [[../raw/Back-end/Java.md#Stream]]

## 关联笔记
- [[java/java-collections]] — Stream 的常见数据源
- [[java/java-thread]] — 并行流底层 ForkJoinPool 原理

## 待补充/疑问
- 自定义 Collector 实现
