# Wiki Zettelkasten 改造实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将当前 15 个主题级 Wiki 页面（60-120 行/页）改造为约 52 个原子笔记（15-30 行/笔记）+ 10 个领域 MOC，提升 LLM 查询的精确命中率和信噪比。

**Architecture:** 3 层检索架构：Index.md（关键词映射表，查询第一跳）→ domain/_moc.md（领域全景，可选第二跳）→ domain/atomic-note.md（单一概念）。旧页面标记 `status: 废弃` 而非删除。4 阶段迁移，先试点 Java。

**Tech Stack:** Markdown + YAML frontmatter + Obsidian wikilinks

---

## 前置：文件结构总览

### 新建文件（~52 原子笔记 + 10 MOC + 1 模板）

```
Wiki/
├── _template.md              # 新建：Zettelkasten 版原子笔记模板
├── java/
│   ├── _moc.md               # 新建：Java 领域 MOC
│   ├── jvm-memory.md         # 新建：JVM 内存模型
│   ├── java-data-types.md    # 新建：数据类型
│   ├── java-collections.md   # 新建：集合框架
│   ├── java-stream.md        # 新建：Stream API
│   ├── java-io.md            # 新建：IO 流体系
│   ├── java-thread.md        # 新建：多线程基础
│   ├── thread-pool.md        # 新建：线程池
│   └── java-reflection.md    # 新建：反射机制
├── spring/
│   ├── _moc.md               # 新建：Spring 领域 MOC
│   ├── spring-ioc.md
│   ├── spring-aop.md
│   ├── spring-boot-autoconfig.md
│   ├── spring-cloud-nacos.md
│   ├── spring-cloud-feign.md
│   ├── spring-cloud-gateway.md
│   ├── spring-cache.md
│   └── spring-transaction.md
├── database/
│   ├── _moc.md               # 新建：数据库领域 MOC
│   ├── storage-engine.md
│   ├── innodb-btree.md
│   ├── innodb-mvcc.md
│   ├── mysql-index-optimize.md
│   └── sharding.md
├── architecture/
│   ├── _moc.md               # 新建：架构领域 MOC
│   ├── oauth2.md
│   ├── jwt.md
│   └── sso-comparison.md
├── docker/
│   └── _moc.md               # 待拆分：仅建 MOC 占位
├── elasticsearch/
│   └── _moc.md
├── message-queue/
│   └── _moc.md
├── mybatis/
│   └── _moc.md
├── testing/
│   └── _moc.md
└── yudao/
    └── _moc.md
```

### 修改文件

| 文件 | 变更类型 |
|------|---------|
| `Wiki/Index.md` | 重写：分类列表 → 关键词映射表 |
| `Wiki/log.md` | 追加：每条操作后追记日志 |
| `Wiki/java-core.md` | 标记废弃 + 内容替换 |
| `Wiki/spring.md` | 标记废弃 + 内容替换（Phase 2） |
| `Wiki/database.md` | 标记废弃 + 内容替换（Phase 2） |
| `Wiki/architecture.md` | 标记废弃 + 内容替换（Phase 2） |
| `Wiki/message-queue.md` | 标记废弃 + 内容替换（Phase 2） |
| `Wiki/docker.md` | 标记废弃 + 内容替换（Phase 2） |
| `Wiki/elasticsearch.md` | 标记废弃 + 内容替换（Phase 2） |
| `Wiki/mybatis.md` | 标记废弃 + 内容替换（Phase 2） |
| `Wiki/testing.md` | 标记废弃 + 内容替换（Phase 2） |
| `Wiki/yudao.md` | 标记废弃 + 内容替换（Phase 2） |
| `Wiki/entities.md` | 标记废弃 + 内容替换（Phase 2） |
| `Prompt/Query.md` | 更新查询决策树 |
| `Prompt/Ingest.md` | 加入 MOC + Index 同步步骤 |
| `Prompt/Lint.md` | 加入 4 项 ZK 专项检查，移除 2 项 |
| `CLAUDE.md` | 更新目录结构 + 模板说明 |

---

### Phase 1: Java 领域试点

#### Task 1: 创建 `Wiki/_template.md`

**Files:**
- Create: `Wiki/_template.md`

- [ ] **Step 1: 写入 Zettelkasten 版模板**

```markdown
---
title: 概念名称
aliases:            # 必填：关键词别名，提升 LLM 匹配精度
  - 同义词
  - 英文名
  - 相关术语
status: draft       # draft | ready | review
source: [[../raw/xxx/xxx.md#章节]]  # 只保留主要来源
tags:
  - domain/领域名
  - concept/概念分类
---

## 核心内容
（15-30 行，聚焦单一概念，密集链接到其他原子笔记）

## 引用来源
- [[../raw/xxx/xxx.md#章节]]

## 关联笔记
- [[related-note]] — 关联说明（1 句，帮助 LLM 判断是否需要跳转）
- [[another-note]] — 关联说明

## 待补充/疑问
```

- [ ] **Step 2: 验证文件创建**

验证：Read `Wiki/_template.md`，确认 frontmatter 包含 aliases、source、tags，正文包含 4 个区块（核心内容/引用来源/关联笔记/待补充）。

---

#### Task 2: 创建 `Wiki/java/_moc.md`（Java 领域 MOC）

**Files:**
- Create: `Wiki/java/_moc.md`

- [ ] **Step 1: 写入 Java MOC 内容**

```markdown
---
title: Java 领域地图
status: ready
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
```

- [ ] **Step 2: 验证 MOC**

验证：Read `Wiki/java/_moc.md`，确认：
- frontmatter 有 `moc` tag
- 原子笔记清单覆盖 8 个笔记
- 每行有摘要和优先级
- 有关联 Raw 和关联领域链接

---

#### Task 3: 创建 `Wiki/java/jvm-memory.md`

**Files:**
- Create: `Wiki/java/jvm-memory.md`

来源：`Raw/Back-end/Java.md` 中的 JVM 内存区域、GC ROOTs、堆栈内容。

- [ ] **Step 1: 写入原子笔记**

```markdown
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
```

- [ ] **Step 2: 验证原子笔记**

验证：Read 确认内容，计数 ≤ 30 行核心内容，出链 ≥ 2，aliases 字段完整。

---

#### Task 4: 创建 `Wiki/java/java-data-types.md`

**Files:**
- Create: `Wiki/java/java-data-types.md`

- [ ] **Step 1: 写入原子笔记**

```markdown
---
title: Java 数据类型
aliases:
  - 基本类型
  - 引用类型
  - 包装类
  - 自动拆装箱
  - Data Types
status: ready
source: [[../raw/Back-end/Java.md#Java 基础]]
tags:
  - domain/java
  - concept/language-basics
---

## 核心内容

**基本类型（8 种）：**
- byte(1B) / short(2B) / int(4B) / long(8B) / float(4B) / double(8B) / char(2B) / boolean(未定)
- 存储在栈上（局部变量）或堆中（实例字段）

**引用类型：**
- 类 / 接口 / 数组 / 枚举
- 变量存的是对象引用（指针），对象本身在堆上

**自动拆装箱：**
- `Integer i = 100` → `Integer.valueOf(100)`（缓存 -128~127）
- `int n = i` → `i.intValue()`
- 循环中避免拆装箱（性能损耗）

**String：**
- 不可变（final char[]），线程安全
- 字符串常量池（堆中），`new String("a")` 创建新对象
- StringBuilder（线程不安全）vs StringBuffer（线程安全，加锁）

→ 详见 [[java/jvm-memory]] — 栈/堆分配的基础

## 引用来源
- [[../raw/Back-end/Java.md#Java 基础]]

## 关联笔记
- [[java/jvm-memory]] — 基本类型 vs 引用类型在内存中的存储位置
- [[java/java-collections]] — 泛型擦除后基本类型的装箱问题

## 待补充/疑问
- 值类型（Value Type）在 Project Valhalla 中的进展
```

- [ ] **Step 2: 验证**

验证：Read 确认出链 ≥ 2，核心内容 ≤ 30 行。

---

#### Task 5: 创建 `Wiki/java/java-collections.md`

**Files:**
- Create: `Wiki/java/java-collections.md`

- [ ] **Step 1: 写入原子笔记**

```markdown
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
```

- [ ] **Step 2: 验证**

验证：Read 确认。出链 ≥ 2，核心内容 ≤ 30 行。

---

#### Task 6: 创建 `Wiki/java/java-stream.md`

**Files:**
- Create: `Wiki/java/java-stream.md`

- [ ] **Step 1: 写入原子笔记**

```markdown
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
```

- [ ] **Step 2: 验证**

验证：Read 确认。

---

#### Task 7: 创建 `Wiki/java/java-io.md`

**Files:**
- Create: `Wiki/java/java-io.md`

- [ ] **Step 1: 写入原子笔记**

```markdown
---
title: Java IO 流体系
aliases:
  - IO 流
  - 字节流
  - 字符流
  - NIO
  - BIO
status: ready
source: [[../raw/Back-end/Java.md#IO]]
tags:
  - domain/java
  - concept/io
---

## 核心内容

**字节流（8-bit）：** InputStream / OutputStream
- FileInputStream / FileOutputStream
- BufferedInputStream / BufferedOutputStream（带缓冲，8KB）

**字符流（16-bit）：** Reader / Writer
- InputStreamReader / OutputStreamWriter（字节→字符桥接）
- BufferedReader / BufferedWriter（readLine 特性）

**NIO（JDK1.4+）：**
- Channel：双向通道（FileChannel / SocketChannel）
- Buffer：数据的容器（ByteBuffer 等）
- Selector：多路复用（一个线程管理多个 Channel）

**BIO vs NIO vs AIO：**
| 类型 | IO 模型 | 适用场景 |
|------|---------|---------|
| BIO | 同步阻塞 | 连接数少、固定架构 |
| NIO | 同步非阻塞 | 连接数多、短连接 |
| AIO | 异步非阻塞 | 连接数多、长连接（理论好但实际应用有限） |

## 引用来源
- [[../raw/Back-end/Java.md#IO]]

## 关联笔记
- [[java/thread-pool]] — NIO 的 Reactor 模式与线程池协作
- [[java/java-reflection]] — 序列化/反序列化的反射机制

## 待补充/疑问
- AIO 在 JDK8+ 的实际应用现状
```

- [ ] **Step 2: 验证**

验证：Read 确认。

---

#### Task 8: 创建 `Wiki/java/java-thread.md`

**Files:**
- Create: `Wiki/java/java-thread.md`

- [ ] **Step 1: 写入原子笔记**

```markdown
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
```

- [ ] **Step 2: 验证**

验证：Read 确认。

---

#### Task 9: 创建 `Wiki/java/thread-pool.md`

**Files:**
- Create: `Wiki/java/thread-pool.md`

- [ ] **Step 1: 写入原子笔记**

```markdown
---
title: ThreadPoolExecutor 线程池
aliases:
  - 线程池
  - 线程池参数
  - 拒绝策略
  - Thread Pool
  - ThreadPoolExecutor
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
```

- [ ] **Step 2: 验证**

验证：Read 确认。这是查询热点，确保 aliases 覆盖全面。

---

#### Task 10: 创建 `Wiki/java/java-reflection.md`

**Files:**
- Create: `Wiki/java/java-reflection.md`

- [ ] **Step 1: 写入原子笔记**

```markdown
---
title: Java 反射机制
aliases:
  - 反射
  - 动态代理
  - Class 对象
  - Reflection
status: ready
source: [[../raw/Back-end/Java.md#反射]]
tags:
  - domain/java
  - concept/advanced
---

## 核心内容

**反射入口（3 种获取 Class 对象）：**
1. `Class.forName("全类名")` — 最常用
2. `对象.getClass()`
3. `类名.class`

**核心操作：**
- Constructor：`clazz.getDeclaredConstructor().newInstance()`
- Field：`clazz.getDeclaredField("name").set(obj, value)`
- Method：`clazz.getDeclaredMethod("methodName", paramTypes).invoke(obj, args)`

**动态代理：**
- JDK 动态代理：`Proxy.newProxyInstance(classLoader, interfaces, InvocationHandler)` — 目标类必须实现接口
- CGLIB：通过继承生成子类代理 — 目标类无需接口

**Spring 中的应用：** IoC 容器的 Bean 实例化（反射）、AOP 的代理（JDK 动态代理 / CGLIB）

## 引用来源
- [[../raw/Back-end/Java.md#反射]]

## 关联笔记
- [[spring/spring-ioc]] — 反射在 IoC 容器中的核心作用
- [[spring/spring-aop]] — JDK 动态代理 vs CGLIB 在 AOP 中的选择

## 待补充/疑问
- JDK17+ 的反射限制与 `--add-opens` 参数
```

- [ ] **Step 2: 验证**

验证：Read 确认。出链 ≥ 2。

---

#### Task 11: 废弃 `Wiki/java-core.md`

**Files:**
- Modify: `Wiki/java-core.md`

- [ ] **Step 1: 替换 java-core.md 内容**

将原 120 行内容替换为以下废弃标记：

```markdown
---
title: Java 核心知识 · 已废弃
status: 废弃
aliases: []
source: []
tags: []
---

> ⚠️ 此页面已拆分为原子笔记，请参见索引 [[Wiki/Index]] 或 Java 领域地图 [[Wiki/java/_moc|Java 领域]]。
>
> 拆分时间：2026-06-09
> 拆分后文件：java/jvm-memory · java-data-types · java-collections · java-stream · java-io · java-thread · thread-pool · java-reflection
```

- [ ] **Step 2: 验证**

验证：Read `Wiki/java-core.md`，确认 frontmatter `status: 废弃`，正文包含指向 Index 和 Java MOC 的重定向提示。

---

#### Task 12: 更新 `Wiki/Index.md`（Java 试点部分）

**Files:**
- Modify: `Wiki/Index.md`

- [ ] **Step 1: 读取当前 Index.md**

Read `Wiki/Index.md` 获取当前完整内容。

- [ ] **Step 2: 添加 Java 关键词映射表**

在当前 Index.md 的前部（或在保留原有结构的同时）**追加**关键词映射段：

```markdown
## 关键词 → 原子笔记

| 关键词 | 目标笔记 | 领域 |
|--------|---------|------|
| 线程池, ThreadPoolExecutor, 拒绝策略, execute, submit | [[java/thread-pool]] | Java |
| JVM, 内存分配, 堆, 栈, 元空间, GC ROOTs | [[java/jvm-memory]] | Java |
| 数据类型, 基本类型, 引用类型, 包装类, 拆装箱 | [[java/java-data-types]] | Java |
| 集合, ArrayList, HashMap, 红黑树, ConcurrentHashMap | [[java/java-collections]] | Java |
| Stream, 流式编程, filter, map, collect | [[java/java-stream]] | Java |
| IO 流, 字节流, 字符流, NIO, BIO | [[java/java-io]] | Java |
| 多线程, synchronized, ReentrantLock, 线程状态 | [[java/java-thread]] | Java |
| 反射, Class 对象, 动态代理, InvocationHandler | [[java/java-reflection]] | Java |
```

同时确保「领域入口」部分包含：

```markdown
## 领域入口（MOC 导航）
- [[java/_moc|Java 领域]]
```

- [ ] **Step 3: 验证**

验证：Read `Wiki/Index.md`，确认 Java 关键词映射表包含 8 行，MOC 导航包含 Java 条目。

---

#### Task 13: 追记 `Wiki/log.md`

**Files:**
- Modify: `Wiki/log.md`

- [ ] **Step 1: 追加日志条目**

```markdown
## [2026-06-09] ingest | Zettelkasten 改造 Phase 1 — Java 领域试点

- **操作**：java-core.md → 8 原子笔记 + 1 MOC
- **新建**：_template.md, java/_moc.md, java/jvm-memory.md, java/java-data-types.md, java/java-collections.md, java/java-stream.md, java/java-io.md, java/java-thread.md, java/thread-pool.md, java/java-reflection.md
- **废弃**：java-core.md → `status: 废弃`
- **修改**：Index.md → 追加关键词映射表
- **影响范围**：Wiki/Java 领域
- **关联 diff**：Diff/20260609-zk-Phase1.md
```

- [ ] **Step 2: 验证**

验证：Read `Wiki/log.md`，确认新条目存在。

---

#### Task 14: 生成 Phase 1 diff 文件

**Files:**
- Create: `Diff/20260609-zk-Phase1.md`

- [ ] **Step 1: 生成 diff 简述**

```markdown
# Zettelkasten 改造 Phase 1 — Java 领域试点

## 变更清单

| 操作 | 文件 |
|------|------|
| 新建 | Wiki/_template.md |
| 新建 | Wiki/java/_moc.md |
| 新建 | Wiki/java/jvm-memory.md |
| 新建 | Wiki/java/java-data-types.md |
| 新建 | Wiki/java/java-collections.md |
| 新建 | Wiki/java/java-stream.md |
| 新建 | Wiki/java/java-io.md |
| 新建 | Wiki/java/java-thread.md |
| 新建 | Wiki/java/thread-pool.md |
| 新建 | Wiki/java/java-reflection.md |
| 废弃 | Wiki/java-core.md（status: 废弃） |
| 修改 | Wiki/Index.md（追加关键词映射表） |
| 修改 | Wiki/log.md（追记） |

## 当前状态
- Java 领域：9 原子笔记（含 1 查询热点） + 1 MOC 正常运行
- 其余 18 个页面：暂保持旧格式，待 Phase 2 推广

## 审核要点
1. 原子笔记内容是否准确、是否符合 15-30 行约束？
2. 出链密度是否 ≥ 2？
3. MOC 是否覆盖全部 8 个原子笔记？
4. Index.md 关键词映射是否完整？
```

- [ ] **Step 2: 验证**

验证：Read `Diff/20260609-zk-Phase1.md`，确认内容完整。

---

### Phase 2: 推广至全部领域

Phase 2 分为 6 个子阶段，每个子阶段的操作模式与 Phase 1 完全相同。以下给出每个子阶段的原子笔记列表。

#### Task 15: 拆分 Spring 领域

**Files:**
- Create: `Wiki/spring/_moc.md`
- Create: `Wiki/spring/spring-ioc.md`
- Create: `Wiki/spring/spring-aop.md`
- Create: `Wiki/spring/spring-boot-autoconfig.md`
- Create: `Wiki/spring/spring-cloud-nacos.md`
- Create: `Wiki/spring/spring-cloud-feign.md`
- Create: `Wiki/spring/spring-cloud-gateway.md`
- Create: `Wiki/spring/spring-cache.md`
- Create: `Wiki/spring/spring-transaction.md`
- Modify: `Wiki/spring.md`（标记废弃）
- Modify: `Wiki/Index.md`（追加 Spring 关键词映射）
- Modify: `Wiki/log.md`（追记）

**来源 Raw/：** `Raw/Back-end/Spring.md` + `Raw/Back-end/Springboot.md` + `Raw/Back-end/SpringCloud.md`

**每个原子笔记包含：** aliases → 核心内容（15-30 行） → 引用来源 → 关联笔记 → 待补充

- [ ] **Step 1: 创建 `Wiki/spring/_moc.md`**

原子笔记清单包含 8 行，每行带摘要和优先级标记。关联 Raw 为 3 个文件。

- [ ] **Step 2: 创建 8 个 Spring 原子笔记**

1. `spring-ioc.md` — IoC/DI 容器、Bean 生命周期、循环依赖三级缓存
2. `spring-aop.md` — 切面、Pointcut/Advice、JDK 动态代理 vs CGLIB
3. `spring-boot-autoconfig.md` — @EnableAutoConfiguration、Conditional、SPI 加载
4. `spring-cloud-nacos.md` — 注册中心、配置中心、临时/永久实例
5. `spring-cloud-feign.md` — 声明式 HTTP 调用、负载均衡整合
6. `spring-cloud-gateway.md` — 路由、断言、过滤器链
7. `spring-cache.md` — @Cacheable/@CacheEvict/@CachePut、Redis/Caffeine 整合
8. `spring-transaction.md` — @Transactional、传播行为、隔离级别、失效场景

- [ ] **Step 3: 废弃 `Wiki/spring.md`**

替换为与 Task 11 格式一致的废弃标记。

- [ ] **Step 4: 更新 Index.md**

追加 Spring 关键词映射表（8 行）。

- [ ] **Step 5: 追记 log.md 并生成 diff**

---

#### Task 16: 拆分数据库领域

**Files:**
- Create: `Wiki/database/_moc.md`
- Create: `Wiki/database/storage-engine.md`
- Create: `Wiki/database/innodb-btree.md`
- Create: `Wiki/database/innodb-mvcc.md`
- Create: `Wiki/database/mysql-index-optimize.md`
- Create: `Wiki/database/sharding.md`
- Modify: `Wiki/database.md`（标记废弃）
- Modify: `Wiki/Index.md`（追加关键词映射）
- Modify: `Wiki/log.md`（追记）

- [ ] **Step 1: 创建 MOC (`Wiki/database/_moc.md`)**

原子笔记清单 5 行。

- [ ] **Step 2: 创建 5 个数据库原子笔记**

1. `storage-engine.md` — InnoDB vs MyISAM、行锁、事务支持、聚簇索引
2. `innodb-btree.md` — B+ 树结构、页存储、索引组织表、自适应哈希索引
3. `innodb-mvcc.md` — Undo Log、ReadView、快照读 vs 当前读、MVCC 实现
4. `mysql-index-optimize.md` — 最左前缀、覆盖索引、索引下推、Explain 分析
5. `sharding.md` — 分库分表策略、垂直/水平拆分、全局主键、跨分片查询

- [ ] **Step 3: 废弃 `Wiki/database.md`**

- [ ] **Step 4: 更新 Index.md**

- [ ] **Step 5: 追记 log 并生成 diff**

---

#### Task 17: 拆分架构领域

**Files:**
- Create: `Wiki/architecture/_moc.md`
- Create: `Wiki/architecture/oauth2.md`
- Create: `Wiki/architecture/jwt.md`
- Create: `Wiki/architecture/sso-comparison.md`
- Modify: `Wiki/architecture.md`（标记废弃）
- Modify: `Wiki/Index.md`
- Modify: `Wiki/log.md`（追记）

- [ ] **Step 1: 创建 MOC**

- [ ] **Step 2: 创建 3 个架构原子笔记**

1. `oauth2.md` — OAuth2 四种授权模式、授权码流程、刷新令牌、PKCE
2. `jwt.md` — JWT 结构（Header/Payload/Signature）、签名算法、无状态认证、Token 刷新
3. `sso-comparison.md` — 单点登录原理、CAS 协议、OAuth2 做 SSO 的利弊、Session 共享方案

- [ ] **Step 3: 废弃 `Wiki/architecture.md`**

- [ ] **Step 4: 更新 Index**

- [ ] **Step 5: log + diff**

---

#### Task 18: 拆分消息队列/MyBatis 领域

**Files:**
- Create: `Wiki/message-queue/_moc.md`
- Create: `Wiki/message-queue/消息队列核心概念.md`
- Create: `Wiki/message-queue/消息队列对比.md`
- (optional) 按需创建更多原子笔记
- Create: `Wiki/mybatis/_moc.md`
- Create: `Wiki/mybatis/MyBatis执行流程.md`
- Create: `Wiki/mybatis/MyBatis缓存.md`
- (optional) 按需创建更多原子笔记
- Modify: `Wiki/message-queue.md`（标记废弃）
- Modify: `Wiki/mybatis.md`（标记废弃）
- Modify: `Wiki/Index.md`
- Modify: `Wiki/log.md`

- [ ] **Step 1: 创建 message-queue MOC 和原子笔记**

- [ ] **Step 2: 创建 mybatis MOC 和原子笔记**

- [ ] **Step 3: 废弃旧页面并更新索引/日志**

---

#### Task 19: 拆分 Docker/Elasticsearch/Testing/Yudao 领域

**Files:**
- Create: `Wiki/docker/_moc.md`（及原子笔记）
- Create: `Wiki/elasticsearch/_moc.md`（及原子笔记）
- Create: `Wiki/testing/_moc.md`（及原子笔记）
- Create: `Wiki/yudao/_moc.md`（及原子笔记）
- Modify: `Wiki/docker.md`, `Wiki/elasticsearch.md`, `Wiki/testing.md`, `Wiki/yudao.md`（标记废弃）
- Modify: `Wiki/Index.md`
- Modify: `Wiki/log.md`

- [ ] **Step 1: 每个目录创建 MOC + 合理数量的原子笔记**

原子笔记粒度参考：每个概念 15-30 行。例如 docker 可分为（dockerfile/docker-compose/docker-network 等）。

- [ ] **Step 2: 废弃旧页面**

- [ ] **Step 3: 更新 Index 和 log**

---

#### Task 20: 废弃 `Wiki/entities.md`

- [ ] **Step 1: 将 `Wiki/entities.md` 标记为废弃**

```markdown
---
title: 实体定义 · 已废弃
status: 废弃
aliases: []
source: []
tags: []
---

> ⚠️ 此页面已废弃，相关内容已整合到各领域原子笔记中。
> 请参见索引 [[Wiki/Index]]。
```

- [ ] **Step 2: 验证并追记 log**

---

#### Task 21: Phase 2 收尾 — 全量 Index 关键词映射表维护

- [ ] **Step 1: 确认 Index.md 包含所有领域的完整关键词映射表**

验证：Index.md 应包含全部 ~52 个原子笔记的关键词映射 + 所有 MOC 导航链接。

- [ ] **Step 2: 生成 Phase 2 diff 汇总**

---

### Phase 3: 工作流适配

#### Task 22: 更新 `Prompt/Query.md`

**Files:**
- Modify: `Prompt/Query.md`

- [ ] **Step 1: 更新查询决策树**

搜索 `Prompt/Query.md` 中的旧查询流程，替换为原子笔记版新流程。

核心变更区域：

```markdown
## 查询决策树

1. Index 关键词匹配
   ├─ 精确匹配 1 个原子笔记 → 直读 → 回答
   ├─ 匹配多个原子笔记 → 读全部 → 综合回答
   └─ 匹配到 MOC → 读 MOC → 判断下钻哪些原子笔记

2. 补充：追踪关联笔记（aliases 字段辅助跨语言匹配）

3. 沉淀：判断是否值得沉淀回 Wiki（与旧模板相同逻辑）
   ├─ 新的跨页面综合对比 → 新建/更新原子笔记
   ├─ 补充未覆盖信息 → 更新已有原子笔记
   └─ 可复用的参考 → 更新/新建原子笔记
```

具体操作步骤：
1. 读 `Index.md` 关键词映射表，匹配查询关键词
2. 精确命中 1 个原子笔记 → Read 该笔记 → 引用回答
3. 命中多个原子笔记 → Read 全部 → 综合回答
4. 匹配到 MOC → Read MOC → 根据各笔记摘要决定下钻目标
5. 沉淀判断：与现有流程相同，但新建/更新的是原子笔记（非主题页）
6. 沉淀后同步更新 MOC + Index

- [ ] **Step 2: 验证**

验证：Read `Prompt/Query.md`，确认旧查询流程「Index(分类列表) → 读全页(60-120行) → 页内扫描 → 回答」已被替换为新决策树。

---

#### Task 23: 更新 `Prompt/Ingest.md`

**Files:**
- Modify: `Prompt/Ingest.md`

- [ ] **Step 1: 更新摄入流程**

旧流程：
```
读 Raw → 找到已有主题页 → 追加内容 → 页面不断增胖
```

新流程：
```
读 Raw → 判断原子概念归属
  → 已有原子笔记？更新内容（保持 15-30 行）
  → 新概念？新建原子笔记（遵循 _template.md）
  → 同步更新 domain/_moc.md（新增条目）
  → 同步更新 Index.md（新增关键词→笔记映射）
  → 重要修改生成 diff 到 Diff/ 目录
  → 追记 log.md
```

关键约束：
- 每个原子笔记恒定 15-30 行，严禁「增胖」
- 新建笔记门槛低：概念独立即可开新页
- 摄入后必须同时维护 MOC + Index（避免知识失联）
- 同领域笔记使用域前缀命名（java-xxx, spring-xxx）

- [ ] **Step 2: 验证**

验证：Read `Prompt/Ingest.md`，确认包含「同步更新 MOC」和「同步更新 Index」步骤。

---

#### Task 24: 更新 `Prompt/Lint.md`

**Files:**
- Modify: `Prompt/Lint.md`

- [ ] **Step 1: 更新校验项列表**

新增 4 项 ZK 专项检查（替换 2 项旧检查）：

```markdown
### 新增检查项（Zettelkasten 体系）

| 检查项 | 描述 | 严重度 |
|--------|------|--------|
| `moc-completeness` | MOC 是否覆盖该领域全部原子笔记（Glob 扫描领域目录 → 比对 MOC 清单） | 🔴 高 |
| `link-density` | 每个原子笔记的出链数 ≥ 2（排除关联 Raw/Index/log 等非知识笔记） | 🟡 中 |
| `orphan-check` | 无任何入链的原子笔记（Grep 搜索 `[[笔记名]]` 在全 Wiki 中的出现） | 🟡 中 |
| `alias-sync` | 原子笔记的 aliases 是否与 Index 关键词映射一致（YAML 解析比对） | 🟢 低 |

### 移除项

| 旧检查项 | 原因 |
|----------|------|
| `content-consistency`（跨页同一概念释义一致性） | 原子笔记天然只有一个概念，无需跨页校验 |
| 关联矩阵检查 | 由 MOC + 链接密度组合替代 |
```

- [ ] **Step 2: 验证**

验证：Read `Prompt/Lint.md`，确认 4 项新增检查项存在，2 项移除项已标记。

---

#### Task 25: 更新 `CLAUDE.md`

**Files:**
- Modify: `CLAUDE.md`（项目根目录）

- [ ] **Step 1: 更新目录结构**

将 `Wiki/` 目录结构从旧格式：

```
Wiki/
├── Template.md
├── Index.md
├── log.md
├── java-core.md
├── spring.md
├── database.md
...
```

更新为新格式：

```
Wiki/
├── _template.md           # 原子笔记模板（aliases + 精简 frontmatter）
├── Index.md               # 关键词映射表 + MOC 导航
├── log.md                 # 操作日志
│
├── java/                  # 领域目录
│   ├── _moc.md            # MOC 枢纽
│   ├── jvm-memory.md      # 原子笔记
│   └── ...
├── spring/
│   ├── _moc.md
│   └── ...
...
```

- [ ] **Step 2: 更新 Wiki 页面规范**

将「YAML Frontmatter」规范和「页面结构」表的引用指向 `_template.md`。

移除 `source_count` / `sensitivity` / `owners` 字段的说明。

- [ ] **Step 3: 验证**

验证：Read `CLAUDE.md`，确认目录结构已更新，模板引用正确。

---

### Phase 4: 收尾验证

#### Task 26: 全量 Lint 检查

- [ ] **Step 1: 运行全量 Lint 检查**

使用 `Prompt/Lint.md` 运行以下检查：
1. `moc-completeness` — 每个领域目录检查 MOC 是否覆盖全部原子笔记
2. `link-density` — 每个原子笔记出链 ≥ 2
3. `orphan-check` — 无孤立原子笔记
4. `alias-sync` — aliases 与 Index 同步

- [ ] **Step 2: 修复发现的 lint 问题**

- [ ] **Step 3: 检查旧页面废弃状态**

确认所有旧页面（java-core.md, spring.md, database.md, 等）均为 `status: 废弃`，且无活跃入链。

---

#### Task 27: Query 盲测

- [ ] **Step 1: 随机抽 5 个问题验证新体系**

示例问题（可从 Wiki 内容覆盖范围中抽取）：
1. "线程池的拒绝策略有哪些？" → 应精确命中 `java/thread-pool.md`
2. "Spring IoC 和 DI 的关系是什么？" → 应精确命中 `spring/spring-ioc.md`
3. "MVCC 是如何实现事务隔离的？" → 应精确命中 `innodb-mvcc.md`
4. "HashMap 什么时候转红黑树？" → 应精确命中 `java-collections.md`
5. "OAuth2 和 JWT 有什么区别？" → 可能需要读 MOC 后跨笔记综合回答

- [ ] **Step 2: 记录盲测结果**

确保每个问题：
- 匹配到的原子笔记/MOC 正确
- 回答时读取的行数 ≤ 30（单概念）或 ≤ 60（多笔记综合）
- 引用来源标注正确

- [ ] **Step 3: 修复盲测发现的问题**

---

#### Task 28: 最终清理 + 更新 `Wiki/log.md`

- [ ] **Step 1: 确认无残留问题**

- [ ] **Step 2: 追记 Phase 2-4 日志**

```markdown
## [2026-06-09] ingest | Zettelkasten 改造 Phase 2/3/4 — 全领域推广 + 工作流适配 + 收尾验证

- **操作**：全量 wiki 页面完成 Zettelkasten 化改造
- **新建**：~42 原子笔记 + 9 MOC
- **废弃**：全部 13 个旧主题页 → `status: 废弃`
- **修改**：Index.md（全量关键词映射表）、Query.md、Ingest.md、Lint.md、CLAUDE.md
- **影响范围**：Wiki/ 整体、Prompt/ 全流程、CLAUDE.md
- **关联 diff**：Diff/20260609-zk-Phase2.md
```

- [ ] **Step 3: 生成最终状态报告**

统计：
- 原子笔记总数：~52
- MOC 总数：10
- 旧页面废弃：13
- 工作流文件更新：4
- Lint 问题数：≤ 改造前

---

## 依赖关系

```
Task 1 (_template.md) ──→ Tasks 3-10 (Java 原子笔记) ──→ Task 11 (废弃 java-core.md)
                                                              │
                                                              └──→ Task 12 (更新 Index.md)
                                                              └──→ Task 13 (log) ──→ Task 14 (diff)

Phase 1 (Tasks 1-14) ────→ Phase 2 (Tasks 15-21) ────→ Phase 3 (Tasks 22-25) ────→ Phase 4 (Tasks 26-28)
                                                                                            │
                                                                                            └──→ 完成
```

- Phase 1 必须在 Phase 2 之前完成（验证流程后推广）
- Phase 3（工作流适配）可与 Phase 2 并行
- Phase 4 必须在 Phase 1-3 全部完成后进行

## 验证清单

- [ ] Phase 1: Java 领域 8 原子笔记 + 1 MOC 创建完成，java-core.md 标记废弃
- [ ] Phase 2: 全部 ~52 原子笔记 + 10 MOC 创建完成，旧页面全部标记废弃
- [ ] Phase 3: Query.md / Ingest.md / Lint.md / CLAUDE.md 更新完成
- [ ] Phase 4: Lint 无高严重度问题，Query 盲测 5/5 通过
- [ ] 最终: Wiki/log.md 包含完整操作记录
