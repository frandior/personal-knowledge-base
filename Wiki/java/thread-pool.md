---
title: ThreadPoolExecutor 线程池
aliases:
  - 线程池
  - 线程池参数
  - 拒绝策略
  - Thread Pool
  - ThreadPoolExecutor
  - execute
  - submit
status: ready
source: [[../raw/Back-end/Java.md#线程池]]
tags:
  - domain/java
  - concept/concurrency
---

## 核心内容

**7 个构造参数：**

| 参数 | 说明 |
|------|------|
| corePoolSize | 核心线程数 |
| maximumPoolSize | 最大线程数 |
| keepAliveTime | 空闲线程存活时间 |
| unit | 时间单位 |
| workQueue | 阻塞队列（ArrayBlockingQueue / LinkedBlockingQueue / SynchronousQueue） |
| threadFactory | 线程工厂（命名/守护标志） |
| handler | 拒绝策略 |

**4 步决策链：**
```
提交任务 → ① 核心线程 < corePoolSize？→ 新建核心线程
          → ② 队列未满？→ 入队等待
          → ③ 当前线程 < maximumPoolSize？→ 新建临时线程
          → ④ 执行拒绝策略
```

**4 种拒绝策略：**

| 策略 | 行为 |
|------|------|
| AbortPolicy（默认） | 抛 RejectedExecutionException |
| CallerRunsPolicy | 调用者线程直接执行 |
| DiscardPolicy | 丢弃，不抛异常 |
| DiscardOldestPolicy | 丢弃队列最旧任务，重提 |

**提交方式：** `execute(Runnable)` 无返回值 / `submit(Callable)` 返回 Future

## 引用来源
- [[../raw/Back-end/Java.md#线程池]]

## 关联笔记
- [[java/java-thread]] — 前置概念：多线程基础
- [[java/java-io]] — NIO 的 Reactor 模式与线程池的协作

## 待补充/疑问
- 动态调参方案（setCorePoolSize / setMaximumPoolSize）
- Worker 的 AQS 实现细节
