---
title: JVM 内存模型
aliases:
  - Java 内存区域
  - 堆栈
  - 元空间
  - JVM Memory
status: ready
source: [[../raw/Back-end/Java.md#JVM]]
tags:
  - domain/java
  - concept/jvm
---

## 核心内容

**运行时数据区：**
- 程序计数器：线程私有，记录字节码行号
- 虚拟机栈：线程私有，每个方法对应一个栈帧（局部变量表+操作数栈）
- 本地方法栈：native 方法调用栈
- **堆（Heap）**：线程共享，GC 主要区域，分新生代/老年代
- **方法区（元空间）**：类信息、常量、静态变量，JDK8+ 改为本地内存

**GC ROOTs 对象：**
- 虚拟机栈引用的对象
- 静态属性引用的对象
- 常量引用的对象
- native 方法引用的对象

→ 详见 [[java/java-thread]] — 线程私有区域的原理基础

## 引用来源
- [[../raw/Back-end/Java.md#JVM]]

## 关联笔记
- [[java/java-thread]] — 线程私有区域（栈/PC）的运行时体现
- [[java/java-data-types]] — 基本类型在栈中的存储 vs 引用类型在堆中的存储

## 待补充/疑问
- G1 GC 的 Region 划分细节
