---
title: Java 核心概念
status: ready
owners: 个人知识库
source_count: 1
last_reviewed: 2026-06-08
sensitivity: internal
tags:
  - backend
  - java
---

## 摘要
Java 核心语言基础概念的汇总页面，涵盖内存模型、基本类型、集合框架、IO流、多线程、反射等核心知识。

## 核心内容

### JVM 内存分配
| 空间 | 作用 |
|------|------|
| 栈 | 方法运行时使用的空间 |
| 堆 | 存储对象或数组（new 创建） |
| 元空间 | 存储 class 文件 |
| 本地方法栈 | JVM 使用 |
| 寄存器 | CPU 使用 |

> 关键规则：传递基本类型时，形参改变不影响实参;传递引用类型时，形参改变影响实参（指向同一堆地址）。

### 数据类型体系
- 基本类型：byte → short → int → long → float → double（隐式转换从小到大）
- 引用类型：数组、类、接口
- 包装类：基本类型的对象封装，支持自动拆装箱

### 常用 API
- **String**：不可变字符序列，串池复用机制
- **StringBuilder**：可变字符串，高性能拼接
- **ArrayList**：动态数组实现，自动扩容
- **HashMap**：数组+链表+红黑树，JDK8后链表超8且数组≥64转红黑树
- **Stream**：函数式数据处理，filter/map/collect 三阶段操作

### I/O 流体系
```
字节流：InputStream/OutputStream → FileInputStream/FileOutputStream → BufferedInputStream/BufferedOutputStream
字符流：Reader/Writer → FileReader/FileWriter → BufferedReader/BufferedWriter
```

### 多线程
- 创建方式：继承Thread、实现Runnable、实现Callable+FutureTask
- 同步机制：synchronized、ReentrantLock
- 线程池：ExecutorService，最大线程数 = CPU核心数

### 反射
- 核心类：Class、Constructor、Field、Method
- 主要用途：动态创建对象、获取类信息、动态代理

## 引用来源
- [[../raw/Back-end/Java.md]]

## 关联页面
- [[spring]]
- [[mybatis]]
- [[database]]

## 待补充/疑问
- 反射的性能优化策略待补充
- NIO 内容缺失，需要补充
