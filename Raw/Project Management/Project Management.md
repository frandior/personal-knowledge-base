# 规范驱动开发（SSD）

```mermaid
flowchart TB
    subgraph D[自动化执行]
        1.目标:生成产物
        2.输入:task.md
        3.核心活动:Agent逐一执行任务
        4.输出:代码
    end
    subgraph C[任务分解]
        1.目标:一步步怎么做
        2.输入:plan.md
        3.核心活动:Agent分析方案并拆解为可执行任务
        4.输出:task.md
    end
    subgraph B[技术规划]
        1.目标:决定如何做
        2.输入:spec.md
        3.核心活动:Agent进行技术选项和架构设计
        4.输出:plan.md
    end
    subgraph A[定义目标]
       1.目标:澄清做什么和为什么
       2.输入:需求文档PRD
       3.核心活动:人机协作头脑风暴
       4.输出:spec.md
    end
    A ---> B ---> C---> D
```