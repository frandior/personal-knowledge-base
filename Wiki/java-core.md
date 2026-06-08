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

#### 创建方式
| 方式 | 特点 |
|------|------|
| 继承 Thread 类 | 简单但受单继承限制 |
| 实现 Runnable 接口 | 无返回值，无异常抛出 |
| 实现 Callable + FutureTask | 有返回值，可抛异常 |

#### 同步机制
- `synchronized`：JVM 层面，隐式锁，自动释放
- `ReentrantLock`：JDK 层面，可中断、可定时、可设为公平锁

#### 线程池（ThreadPoolExecutor）

线程池通过复用已创建的线程来降低资源消耗，同时通过队列缓冲任务实现流量削峰。

**核心构造参数（7 个）：**

| 参数 | 作用 |
|------|------|
| `corePoolSize` | 核心线程数 — 即使空闲也保留（默认不回收） |
| `maximumPoolSize` | 最大线程数 = 核心 + 临时 |
| `keepAliveTime` | 非核心线程空闲存活时间 |
| `unit` | 时间单位（如 TimeUnit.SECONDS） |
| `workQueue` | 阻塞队列，如 `ArrayBlockingQueue` |
| `threadFactory` | 线程工厂，用于定制线程名/优先级 |
| `handler` | 拒绝策略，线程池满时的处理方式 |

**任务分配机制（4 步决策链）：**

1. 检查 `当前工作线程数 < corePoolSize` → 是则创建核心线程执行
2. 检查是否有空闲核心线程 → 是则复用空闲线程
3. 尝试入队阻塞队列 → 队列未满则排队等待
4. 队列已满 → 创建临时（非核心）线程执行，直到 `maximumPoolSize`
5. 超过 `maximumPoolSize` → 执行拒绝策略

> 流程示意参见 [[../raw/Back-end/Java.md#线程池]] 中的 Mermaid 流程图。

**提交任务的方式：**
- `execute(Runnable)` — 无需返回值
- `submit(Callable)` — 返回 `Future<T>`，可通过 `future.get()` 获取结果或等待超时

**4 种拒绝策略：**
| 策略 | 行为 |
|------|------|
| `AbortPolicy`（默认） | 抛 `RejectedExecutionException` |
| `CallerRunsPolicy`（推荐） | 由提交任务的线程自己执行 |
| `DiscardPolicy` | 直接丢弃任务 |
| `DiscardOldestPolicy` | 丢弃队列最旧任务后重试 |

> 线程池的核心设计哲学：**核心线程常驻 → 阻塞队列缓冲 → 临时线程救火 → 拒绝策略兜底**。

### 反射
- 核心类：Class、Constructor、Field、Method
- 主要用途：动态创建对象、获取类信息、动态代理

## 引用来源
- [[../raw/Back-end/Java.md]] — 多线程、线程池、拒绝策略、阻塞队列

## 关联页面
- [[spring]]
- [[mybatis]]
- [[database]]
- [[architecture]]（线程池在微服务架构中的应用）

## 待补充/疑问
- 反射的性能优化策略待补充
- NIO 内容缺失，需要补充
- 线程池动态调整参数方案（如 `setCorePoolSize()`）待补充
- `ThreadPoolExecutor` 的 `Worker` 实现细节（AQS 工作原理）待补充
