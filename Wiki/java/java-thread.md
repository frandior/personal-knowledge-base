---
title: Java 多线程基础
aliases:
  - 线程创建
  - synchronized
  - ReentrantLock
  - 线程状态
  - Thread
status: ready
source: [[../raw/Back-end/Java.md#多线程]]
tags:
  - domain/java
  - concept/concurrency
---

## 核心内容

**3 种创建方式：**
1. extends Thread — 重写 run()
2. implements Runnable — 实现 run()，无返回值
3. implements Callable — 实现 call()，有返回值，配合 FutureTask

**线程状态（6 种）：** NEW → RUNNABLE ↔ WAITING/TIMED_WAITING/BLOCKED → TERMINATED

**同步机制：**
- synchronized：可重入锁，修饰方法/代码块/静态方法
  - 锁对象：实例方法锁 this，静态方法锁 Class
- ReentrantLock：手动 lock/unlock，支持公平锁、可中断、Condition 条件等待
  - **优先选择 synchronized**（简洁，JVM 优化，无手动释放风险）
  - ReentrantLock 用于：需要公平锁、可中断锁、超时获取锁、多 Condition 场景

**volatile：** 保证可见性（内存屏障），不保证原子性

## 引用来源
- [[../raw/Back-end/Java.md#多线程]]

## 关联笔记
- [[java/thread-pool]] — 基于线程的线程池高级管理
- [[java/jvm-memory]] — 线程私有区域（栈）的内存分配

## 待补充/疑问
- ThreadLocal 的内存泄漏风险及弱引用原理
