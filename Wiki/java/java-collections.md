---
title: Java 集合框架
aliases:
  - 集合
  - ArrayList
  - HashMap
  - 红黑树
  - Collections
status: ready
source: [[../raw/Back-end/Java.md#集合框架]]
tags:
  - domain/java
  - concept/collections
---

## 核心内容

**List 体系：**
- ArrayList：数组实现，随机访问 O(1)，插入/删除 O(n)，初始容量 10，1.5 倍扩容
- LinkedList：双向链表实现，插入/删除 O(1)，随机访问 O(n)

**Map 体系：**
- HashMap：数组+链表+红黑树（≥8 链表→红黑树，≤6 红黑树→链表）
  - 初始容量 16，负载因子 0.75，2 倍扩容
  - key 允许 null（放在 table[0]），线程不安全
- LinkedHashMap：双向链表维护插入/访问顺序
- TreeMap：红黑树实现，key 按自然顺序/Comparator 排序

**Set 体系：**
- HashSet：基于 HashMap（dummy value）
- TreeSet：基于 TreeMap

**线程安全：**
- ConcurrentHashMap：分段锁（JDK7）→ CAS+synchronized（JDK8）
- CopyOnWriteArrayList：写时复制，适合读多写少

## 引用来源
- [[../raw/Back-end/Java.md#集合框架]]

## 关联笔记
- [[java/java-data-types]] — 泛型与集合的类型擦除
- [[java/java-stream]] — 集合数据的函数式处理

## 待补充/疑问
- HashMap 在并发下 put 导致死循环的 JDK7 问题
