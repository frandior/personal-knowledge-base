---
title: "项目结构 | yudao-cloud 开发指南"
source: "https://cloud.iocoder.cn/project-intro/#_2-yudao-framework"
author:
  - "[[芋道源码]]"
published:
created: 2026-07-20
description: "RuoYi-Vue 全新 Cloud 版本，优化重构所有功能。基于 Spring Cloud Alibaba + MyBatis Plus + Vue & Element 实现的后台管理系统 + 微信小程序，支持 RBAC 动态权限、数据权限、SaaS 多租户、Activiti + Flowable 工作流、三方登录、支付、短信、商城、WMS、IM 即时通讯等功能。"
tags:
  - "clippings"
---
## 项目结构

![项目结构](https://cloud.iocoder.cn/img/%E9%A1%B9%E7%9B%AE%E7%BB%93%E6%9E%84/01.png)


## 👻 后端结构

后端采用模块化的架构，按照功能拆分成多个 Maven Module，提升开发与研发的效率，带来更好的可维护性。

一共有 **四** 类 Maven Module：

| Maven Module | 作用 |
| --- | --- |
| `yudao-dependencies` | Maven 依赖版本管理 |
| `yudao-framework` | Java 框架拓展 |
| `yudao-module-xxx` | XXX 功能的 Module 模块 |
| `yudao-server` | 管理后台 + 用户 App 的服务端 |

下面，我们来逐个看看。

### 1\. yudao-dependencies

该模块是一个 Maven Bom，只有一个 [`pom.xml`](https://github.com/YunaiV/yudao-cloud/blob/master/yudao-dependencies/pom.xml) 文件，定义项目中所有 Maven 依赖的 **版本号** ，解决依赖冲突问题。

> 详细的解释，可见 [《微服务中使用 Maven BOM 来管理你的版本依赖 》](http://www.iocoder.cn/maven/bom?yudao) 文章。

从定位上来说，它和 Spring Boot 的 [`spring-boot-starter-parent`](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-parent) 和 Spring Cloud 的 [`spring-cloud-dependencies`](https://mvnrepository.com/artifact/org.springframework.cloud/spring-cloud-dependencies) 是一致的。

虽然说，直接在根目录 [`pom.xml`](https://github.com/YunaiV/yudao-cloud/blob/master/pom.xml) 管理依赖版本会更加方便，也符合绝大多数程序员的认知。但是要额外考虑一个场景，如果每个 `yudao-module-xxx` 模块都维护在一个独立的 Git 仓库，那么 `yudao-dependencies` 就可以在多个 `yudao-module-xxx` 模块下复用。

### 2\. yudao-framework

该模块是 `yudao-cloud` 项目的框架封装，其下的每个 Maven Module 都是一个组件，分成两种类型：

① 技术组件：技术相关的组件封装，例如说 MyBatis、Redis 等等。

| Maven Module | 作用 |
| --- | --- |
| `yudao-common` | 定义基础 pojo 类、枚举、工具类等 |
| `yudao-spring-boot-starter-web` | Web 封装，提供全局异常、访问日志等 |
| `yudao-spring-boot-starter-websocket` | WebSocket 封装，提供 Token 认证、WebSocket 集群广播、Message 监听 |
| `yudao-spring-boot-starter-security` | 认证授权，基于 Spring Security 实现 |
| `yudao-spring-boot-starter-mybatis` | 数据库操作，基于 MyBatis Plus 实现 |
| `yudao-spring-boot-starter-redis` | 缓存操作，基于 Spring Data Redis + Redisson 实现 |
| `yudao-spring-boot-starter-mq` | 消息队列，基于 Redis 实现，支持集群消费和广播消费 |
| `yudao-spring-boot-starter-job` | 定时任务，基于 Quartz 实现，支持集群模式 |
| `yudao-spring-boot-starter-protection` | 服务保障，提供幂等、分布式锁、限流、熔断等功能 |
| `yudao-spring-boot-starter-excel` | Excel 导入导出，基于 EasyExcel 实现 |
| `yudao-spring-boot-starter-monitor` | 服务监控，提供链路追踪、日志服务、指标收集等功能 |
| `yudao-spring-boot-starter-test` | 单元测试，基于 Junit + Mockito 实现 |
| `yudao-spring-boot-starter-file` 【已合并】 | 文件客户端，支持将文件存储到 S3（MinIO、阿里云、腾讯云、七牛云）、本地、FTP、SFTP、数据库等 |
| `yudao-spring-boot-starter-captcha` 【已合并】 | 验证码 Captcha，提供滑块验证码 |
| `yudao-spring-boot-starter-flowable` 【已合并】 | 工作流，基于 Flowable 实现 |

友情提示：

- `yudao-spring-boot-starter-file` 组件：自 `2.0.1` 版本，合并到 `yudao-module-infra-server` 模块的 `framework/file` 包下，一方面减少 starter 提升编译速度，一方面只有 infra 模块使用到
- `yudao-spring-boot-starter-captcha` 组件：自 `2.0.1` 版本，合并到 `yudao-module-system-server` 模块的 `framework/captcha` 包下，一方面减少 starter 提升编译速度，一方面只有 system 模块使用到
- `yudao-spring-boot-starter-flowable` 组件：自 `2.0.1` 版本，合并到 `yudao-module-bpm-server` 模块的 `framework/flowable` 包下，一方面减少 starter 提升编译速度，一方面只有 bpm 模块使用到

② 业务组件：业务相关的组件封装，例如说数据字典、操作日志等等。如果是业务组件，名字会包含 `biz` 关键字。

| Maven Module | 作用 |
| --- | --- |
| `yudao-spring-boot-starter-biz-tenant` | SaaS 多租户 |
| `yudao-spring-boot-starter-biz-data-permission` | 数据权限 |
| `yudao-spring-boot-starter-biz-operatelog` 【已合并】 | 操作日志 |
| `yudao-spring-boot-starter-biz-pay` 【已合并】 | 支付客户端，对接微信支付、支付宝等支付平台 |
| `yudao-spring-boot-starter-biz-ip` | 地区 & IP 库 |

友情提示：

- `yudao-spring-boot-starter-biz-operatelog` 组件：自 `2.1.0` 版本，合并到 `yudao-spring-boot-starter-security` 组件的 `operatelog` 包下，主要减少 starter 提升编译速度
- `yudao-spring-boot-starter-biz-pay` 组件：自 `2.5.1` 版本，合并到 `yudao-module-pay` 模块的 `framework/pay` 包下，因为只有它会使用到，更加聚焦收敛

---

每个组件，包含两部分：

1. `core` 包：组件的核心封装，拓展相关的功能。
2. `config` 包：组件的 Spring Boot 自动配置。

![ 示例](https://static.iocoder.cn/images/Yudao/2022-03-01/11.png)

### 3\. yudao-module-xxx

该模块是 XXX 功能的 Module 模块，目前内置了 15 个模块。

| 项目 | 说明 | 是否必须 |
| --- | --- | --- |
| `yudao-module-system` | 系统功能 | √ |
| `yudao-module-infra` | 基础设施 | √ |
| `yudao-module-member` | 会员中心 | x |
| `yudao-module-bpm` | 工作流程 | x |
| `yudao-module-pay` | 支付系统 | x |
| `yudao-module-report` | 大屏报表 | x |
| `yudao-module-mall` | 商城系统 | x |
| `yudao-module-erp` | ERP 系统 | x |
| `yudao-module-crm` | CRM 系统 | x |
| `yudao-module-wms` | WMS 系统 | x |
| `yudao-module-mes` | MES 系统 | x |
| `yudao-module-ai` | AI 大模型 | x |
| `yudao-module-mp` | 微信公众号 | x |
| `yudao-module-iot` | IoT 物联网 | x |
| `yudao-module-im` | IM 即时通讯 | x |

#### 3.1 整体结构

每个模块包含两个 Maven Module，分别是：

| Maven Module | 作用 |
| --- | --- |
| `yudao-module-xxx-api` | 提供给其它模块的 API 定义 |
| `yudao-module-xxx-server` | 模块的功能的具体实现（服务提供者） |

![后端模块结构](https://cloud.iocoder.cn/img/%E5%90%8E%E7%AB%AF%E6%89%8B%E5%86%8C/%E9%A1%B9%E7%9B%AE%E7%BB%93%E6%9E%84/%E5%90%8E%E7%AB%AF%E6%A8%A1%E5%9D%97%E7%BB%93%E6%9E%84-cloud.png)

总结来说，每个模块采用 **三层** 架构 + **非严格** 分层，如下图所示：

![项目分层](https://static.iocoder.cn/images/Yudao/2022-03-01/33.png)

下面，我们来看看每个分层（包）的具体结构。

#### 3.2 Controller 包

![后端 Controller 结构](https://cloud.iocoder.cn/img/%E5%90%8E%E7%AB%AF%E6%89%8B%E5%86%8C/%E9%A1%B9%E7%9B%AE%E7%BB%93%E6%9E%84/%E5%90%8E%E7%AB%AFController-cloud.png)

| 所在包 | 类 | 作用 | 示例 |
| --- | --- | --- | --- |
| `controller.admin` | Controller 类 | 提供给管理后台的 RESTful API，默认以 `admin-api/` 作为前缀。   例如 `admin-api/system/auth/login` 登录接口 | AuthController |
| `controller.admin` | VO 类 | Admin Controller 接口的入参 ReqVO、出参 RespVO | AuthLoginReqVO、AuthLoginRespVO |
| `controller.app` | Controller 类， **以 App 为前缀** | 提供给用户 App 的 RESTful API，默认以 `app-api/` 作为前缀。   例如 `app-api/member/auth/login` 登录接口 | AppAuthController |
| `controller.app` | VO 类， **以 App 为前缀** | App Controller 接口的入参 ReqVO、出参 RespVO | AppAuthLoginReqVO、AppAuthLoginRespVO |
| `controller` | `.http` 文件 | [IDEA Http Client 插件](https://www.iocoder.cn/Spring-Boot/IDEA-HTTP-Client/?yudao) ，模拟请求 RESTful 接口 | AuthController.http |

疑问：为什么 Controller 分成 Admin 和 App 两种？

提供给 Admin 和 App 的 RESTful API 接口是不同的，拆分后更加清晰。

疑问：为什么 VO 分成 Admin 和 App 两种？

相同功能的 RESTful API 接口，对于 Admin 和 App 传入的参数、返回的结果都可能是不同的。例如说，Admin 查询某个用户的基本信息时，可以返回全部字段；而 App 查询时，不会返回 mobile 手机等敏感字段。

疑问：为什么 DO 不作为 Controller 的出入参？

1. 明确每个 RESTful API 接口的出入参。例如说，创建部门时，只需要传入 name、parentId 字段，使用 DO 接参就会导致 type、createTime、creator 等字段可以被传入，导致前端同学一脸懵逼。
2. 每个 RESTful API 有自己独立的 VO，可以更好的设置 Swagger 注解、Validator 校验规则，而让 DO 保持整洁，专注映射好数据库表。

ps：不过考虑到大家的开发方便，代码生成器也支持使用 DO 作为 Controller 的出入参，适用于一些简单的项目，主要看你的选择！

更多推荐阅读：

- [《用户体系》](https://cloud.iocoder.cn/user-center)
- [《接口文档》](https://cloud.iocoder.cn/api-doc)
- [《VO 对象转换、数据翻译》](https://cloud.iocoder.cn/vo/)

#### 3.3 Service 包

![后端 Service 结构](https://cloud.iocoder.cn/img/%E5%90%8E%E7%AB%AF%E6%89%8B%E5%86%8C/%E9%A1%B9%E7%9B%AE%E7%BB%93%E6%9E%84/%E5%90%8E%E7%AB%AFService-cloud.png)

| 所在包 | 类 | 作用 | 示例 |
| --- | --- | --- | --- |
| `service` | Service 接口 | 业务逻辑的接口定义 | AdminUserService |
| `service` | ServiceImpl 类 | 业务逻辑的实现类 | AdminUserServiceImpl |

#### 3.4 DAL 包

![后端 DAL 结构](https://cloud.iocoder.cn/img/%E5%90%8E%E7%AB%AF%E6%89%8B%E5%86%8C/%E9%A1%B9%E7%9B%AE%E7%BB%93%E6%9E%84/%E5%90%8E%E7%AB%AFDAL-cloud.png)

| 所在包 | 类 | 作用 | 示例 |
| --- | --- | --- | --- |
| `dal` | \- | Data Access Layer，数据访问层 |  |
| `dal.dataobject` | DO 类 | Data Object，映射数据库表、或者 Redis 对象 | AdminUserDO |
| `dal.mysql` | Mapper 接口 | 数据库的操作 | AdminUserMapper |
| `dal.redis` | RedisDAO 类 | Redis 的操作 | OAuth2AccessTokenRedisDAO |

疑问：为什么操作 Redis 需要通过 RedisDAO？

Service 直接使用 RedisTemplate 操作 Redis，导致大量 Redis 的操作细节和业务逻辑杂糅在一起，导致代码不够整洁。通过 RedisDAO 类，将每个 Redis Key 像一个数据表一样对待，清晰易维护。

更多推荐阅读：

- [《MyBatis 数据库》](https://cloud.iocoder.cn/mybatis)
- [《MyBatis 联表x分页》](https://cloud.iocoder.cn/mybatis-pro/)
- [《Redis 缓存》](https://cloud.iocoder.cn/redis-cache)

#### 3.5 API 包

![后端API1](https://cloud.iocoder.cn/img/%E5%90%8E%E7%AB%AF%E6%89%8B%E5%86%8C/%E9%A1%B9%E7%9B%AE%E7%BB%93%E6%9E%84/%E5%90%8E%E7%AB%AFAPI1-cloud.png)

| 所在包 | 类 | 作用 | 示例 |
| --- | --- | --- | --- |
| `api` | Api 接口 | 提供给其它模块的 API 接口 | AdminUserApi |
| `api` | ApiImpl 类 | 提供给其它模块的 API 实现类 | AdminUserApiImpl |
| `api` | DTO 类 | Api 接口的入参 ReqDTO、出参 RespDTO | AdminUserRespDTO、SocialUserBindReqDTO |

例如说， `yudao-module-member` 想要访问 `yudao-module-system` 的短信验证码 API，需要引入 `yudao-module-system-api` 模块。示例如下：

![后端API2](https://cloud.iocoder.cn/img/%E5%90%8E%E7%AB%AF%E6%89%8B%E5%86%8C/%E9%A1%B9%E7%9B%AE%E7%BB%93%E6%9E%84/%E5%90%8E%E7%AB%AFAPI2-cloud.png)

更多推荐阅读：

- [《微服务调试（必读）》](https://cloud.iocoder.cn/cloud-debug/)
- [《服务调用 Feign》](https://cloud.iocoder.cn/rpc/)

#### 3.6 MQ 包

| 所在包 | 类 | 作用 | 示例 |
| --- | --- | --- | --- |
| `mq` | \- | Message Queue，消息队列 |  |
| `mq.message` | Message 类 | 发送和消费的消息 | SmsSendMessage |
| `mq.producer` | Producer 类 | 消息的生产者 | SmsProducer |
| `mq.consumer` | Consumer 类 | 消息的消费者 | SmsSendConsumer |

更多推荐阅读：

- [《消息队列（内存）》](https://cloud.iocoder.cn/message-queue/event)
- [《消息队列（Redis）》](https://cloud.iocoder.cn/message-queue/redis)
- [《消息队列（Kafka）》](https://cloud.iocoder.cn/message-queue/kafka)
- [《消息队列（RocketMQ）》](https://cloud.iocoder.cn/message-queue/rocketmq)
- [《消息队列（RabbitMQ）》](https://cloud.iocoder.cn/message-queue/rabbitmq)

#### 3.7 Job 包

| 所在包 | 类 | 作用 | 示例 |
| --- | --- | --- | --- |
| `job` | Job 类 | 定时任务 | DemoJob |

更多推荐阅读：

- [《定时任务》](https://cloud.iocoder.cn/job)

#### 3.8 Enum 包

| 所在包 | 类 | 作用 | 示例 |
| --- | --- | --- | --- |
| `enums` | Enum 类 | 字段的枚举 | SocialTypeEnum |
| `enums` | DictTypeConstants 类 | 数据字典的枚举 | DictTypeConstants |
| `enums` | ErrorCodeConstants 类 | 错误码的枚举 | ErrorCodeConstants |

#### 3.9 其它

| 所在包 | 类 | 作用 | 示例 |
| --- | --- | --- | --- |
| `convert` | Convert 接口 | DTO / VO / DO 等对象之间的转换器 | UserConvert |
| `framework` | \- | 模块自身的框架封装 | YudaoCaptchaConfiguration |

更多推荐阅读：

- [《工具类 Util》](https://cloud.iocoder.cn/util)

### 4\. yudao-gateway

参见 [《服务网关 Spring Cloud Gateway》](https://cloud.iocoder.cn/gateway) 文档。
