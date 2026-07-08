---
title: Java 领域地图
aliases:
  - Java
  - java
  - Java 基础
  - Java 核心
status: ready
source: [[../raw/Back-end/Java.md]]
tags:
  - moc
  - domain/java
---

## 领域概览
Java 核心语言基础：内存模型、数据类型、集合框架、Stream、IO、多线程、线程池、反射。涵盖 JVM 基础到并发编程。

## 原子笔记清单
| 笔记 | 摘要 | 优先级 |
|------|------|--------|
| [[java/jvm-memory]] | 栈/堆/元空间分配规则，GC ROOTs | 基础 |
| [[java/java-data-types]] | 基本类型·引用类型·包装类·自动拆装箱 | 基础 |
| [[java/java-oop]] | 封装继承多态·static/final/abstract·接口演进·内部类 | 基础 |
| [[java/java-collections]] | ArrayList·HashMap·数组+链表+红黑树 | 基础 |
| [[java/java-stream]] | filter/map/collect 函数式数据处理 | 进阶 |
| [[java/java-io]] | 字节流·字符流·缓冲流·NIO | 基础 |
| [[java/java-thread]] | 3 种创建方式·synchronized vs ReentrantLock·状态转换 | 基础 |
| [[java/thread-pool]] | 7 参数·4 步决策链·4 拒绝策略·execute/submit | 🔥 热点 |
| [[java/java-reflection]] | Class·Constructor·Field·Method·动态代理 | 进阶 |

## 关联 Raw 素材
- [[../raw/Back-end/Java.md]]

## 关联领域
- [[spring/_moc|Spring 领域]]
- [[database/_moc|数据库领域]]
