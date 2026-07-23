# Yudao Cloud 开发笔记

---

## BaseMapperX 与 BaseMapper 的区别

### 概述

| 项目            | 来源                                                                  | 说明                           |
| ------------- | ------------------------------------------------------------------- | ---------------------------- |
| `BaseMapper`  | MyBatis-Plus (`com.baomidou.mybatisplus.core.mapper.BaseMapper`)    | MP 原生接口，提供基础 CRUD            |
| `BaseMapperX` | 项目扩展 (`cn.iocoder.yudao.framework.mybatis.core.mapper.BaseMapperX`) | 在 MP 基础上增强，融合 Join 能力 + 项目规范 |

### 继承链差异

```
BaseMapperX<T>
  ├── extends MPJBaseMapper<T>   ← 来自 mybatis-plus-join，提供连表 Join 能力
  └── (间接拥有 BaseMapper<T>)   ← MPJBaseMapper 本身继承了 BaseMapper
```

所以 `BaseMapperX` = **BaseMapper + MPJBaseMapper + 自定义扩展**

### 功能对比

| 能力 | BaseMapper (原生) | BaseMapperX (扩展) |
|------|-------------------|-------------------|
| **基础 CRUD** | insert / delete / update / selectById / selectList / selectPage | 全部继承 |
| **多表 Join** | 不支持（需手写 XML） | 继承 MPJBaseMapper，支持 `selectJoinPage` / `selectJoinList` |
| **分页返回类型** | `IPage<T>`（MP 专有类型） | 统一返回项目 `PageResult<T>` |
| **不分页模式** | 不支持 | `pageSize = PAGE_SIZE_NONE` 时自动切换全量查询 |
| **便捷单条查询** | 需手动构建 Wrapper | `selectOne(field, value)` / `selectOne(f1,v1, f2,v2)` / `selectOne(f1,v1, f2,v2, f3,v3)` |
| **锁查询** | 需手写 `.last("FOR UPDATE")` | `selectOneForUpdate(field, value)` 直接使用 |
| **安全首条查询** | 无（`selectOne` 多条会报错） | `selectFirstOne(field, value)` 取第一条，不抛异常 |
| **批量插入** | 无 | `insertBatch(entities)` / `insertBatch(entities, size)`，SQL Server 自动降级为逐条插入 |
| **批量更新** | 无 | `updateBatch(entities)` / `updateBatch(entities, size)` |
| **批量删除** | 无 | `deleteBatch(field, values)`，values 为空时直接返回 0 |
| **空集合保护** | 无（查所有） | `selectList(field, values)` 当 values 为空返回空列表，不查数据库 |
| **join 分页** | 不支持 | `selectJoinPage(pageParam, clazz, lambdaWrapper)` |

### 源码位置

- `BaseMapperX`: `yudao-framework/yudao-spring-boot-starter-mybatis/src/main/java/cn/iocoder/yudao/framework/mybatis/core/mapper/BaseMapperX.java`
- `BaseMapper`: `com.baomidou.mybatisplus.core.mapper.BaseMapper`（外部依赖 jar）

### 使用建议

- 项目中**所有子模块的 Mapper 都应 extends `BaseMapperX`**，不要直接 extends `BaseMapper`
- 这样才能拿到 `PageResult` 分页、`selectJoinPage` 连表查询、`selectOneForUpdate` 行锁等能力
- 例如 `CrmClueMapper extends BaseMapperX<CrmClueDO>`，直接调用 `selectJoinPage()` 处理后端分页 + 数据权限连表查询


## mapstruct

yudao-module-xxx 修改convert之后需要,重新编译：
* 选中 yudao-module-xxx
* Build ->Build Module ‘yudao-module-xxx’

## 非 cn.iocoder.yudao.module.* 包名的注册

```java
// ydao-server/**/YudaoServerApplication.java
@SpringBootApplication(scanBasePackages = {"${yudao.info.base-package}.server", "${yudao.info.base-package}.module","xxx.xxx.xxx"},
```

## 新建模块

1. File -> new -> module
2. 新建的module修改 version`${revision}`、name `${project.artifactId}`、description
```pom.xml
<parent>  
    <groupId>cn.iocoder.cloud</groupId>  
    <artifactId>yudao</artifactId>  
    <version>${revision}</version>  
</parent>

<name>${project.artifactId}</name>  
<description>  
    新模块介绍
</description>
```
3. 新建API子模块
4. 修改子模块pom，同2，多一个打包方式，删除\<properties>
```pom.xml
<packaging>jar</packaging>
```
5. 添加依赖
```pom.xml
<dependencies>  
    <dependency>  
        <groupId>cn.iocoder.cloud</groupId>  
        <artifactId>yudao-common</artifactId>  
    </dependency>  
</dependencies>
```
6. java文件下添加包 `cn.iocoder.yudao.module.<业务名>`
7. 新建文件夹api和enums
8. 新建biz子模块，同4
9. 添加依赖
```pom.xml

<dependencies>
 <!-- Spring Cloud 基础 -->
	<dependency>
		<groupId>cn.iocoder.cloud</groupId>
		<artifactId>yudao-spring-boot-starter-env</artifactId>
	</dependency>

	<!-- 依赖服务 -->
	<dependency>
		<groupId>cn.iocoder.cloud</groupId>
		<artifactId>yudao-module-system-api</artifactId>
		<version>${revision}</version>
	</dependency>
	<dependency>
		<groupId>cn.iocoder.cloud</groupId>
		<artifactId>yudao-module-infra-api</artifactId>
		<version>${revision}</version>
	</dependency>

	<dependency>
		<groupId>cn.iocoder.cloud</groupId>
		<artifactId>yudao-module-demo-api</artifactId>
		<version>${revision}</version>
	</dependency>

	<!-- 业务组件 -->
	<dependency>
		<groupId>cn.iocoder.cloud</groupId>
		<artifactId>yudao-spring-boot-starter-biz-data-permission</artifactId>
	</dependency>
	<dependency>
		<groupId>cn.iocoder.cloud</groupId>
		<artifactId>yudao-spring-boot-starter-biz-tenant</artifactId>
	</dependency>

	<!-- Web 相关 -->
	<dependency>
		<groupId>cn.iocoder.cloud</groupId>
		<artifactId>yudao-spring-boot-starter-web</artifactId>
	</dependency>

	<dependency>
		<groupId>cn.iocoder.cloud</groupId>
		<artifactId>yudao-spring-boot-starter-security</artifactId>
	</dependency>

	<!-- DB 相关 -->
	<dependency>
		<groupId>cn.iocoder.cloud</groupId>
		<artifactId>yudao-spring-boot-starter-mybatis</artifactId>
	</dependency>

	<dependency>
		<groupId>cn.iocoder.cloud</groupId>
		<artifactId>yudao-spring-boot-starter-redis</artifactId>
	</dependency>

	<!-- RPC 远程调用相关 -->
	<dependency>
		<groupId>cn.iocoder.cloud</groupId>
		<artifactId>yudao-spring-boot-starter-rpc</artifactId>
	</dependency>

	<!-- Registry 注册中心相关 -->
	<dependency>
		<groupId>com.alibaba.cloud</groupId>
		<artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
	</dependency>

	<!-- Config 配置中心相关 -->
	<dependency>
		<groupId>com.alibaba.cloud</groupId>
		<artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
	</dependency>

	<!-- Job 定时任务相关 -->
	<dependency>
		<groupId>cn.iocoder.cloud</groupId>
		<artifactId>yudao-spring-boot-starter-job</artifactId>
	</dependency>

	<!-- 消息队列相关 -->
	<dependency>
		<groupId>cn.iocoder.cloud</groupId>
		<artifactId>yudao-spring-boot-starter-mq</artifactId>
	</dependency>

	<!-- Test 测试相关 -->
	<dependency>
		<groupId>cn.iocoder.cloud</groupId>
		<artifactId>yudao-spring-boot-starter-test</artifactId>
	</dependency>

	<!-- 工具类相关 -->
	<dependency>
		<groupId>cn.iocoder.cloud</groupId>
		<artifactId>yudao-spring-boot-starter-excel</artifactId>
	</dependency>

	<!-- 监控相关 -->
	<dependency>
		<groupId>cn.iocoder.cloud</groupId>
		<artifactId>yudao-spring-boot-starter-monitor</artifactId>
	</dependency>
</dependencies>
```
9.  java文件下添加包 `cn.iocoder.yudao.module.<业务名>`
10. 新建功能包
```
cn.iocoder.yudao.module.<业务名>
├── api
├── controller
│   └── admin
│   └── app
├── enums
├── convert
├── dal
├── job
├── framework
└── enums
```
11. 新建安全配置类

``` java
//SecurityConfiguration.java

package cn.iocoder.yudao.module.<业务名>.framework.security.config;

import cn.iocoder.yudao.framework.security.config.AuthorizeRequestsCustomizer;
import cn.iocoder.yudao.module.infra.enums.ApiConstants;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configurers.AuthorizeHttpRequestsConfigurer;

/**
 * 模块的 Security 配置
 */
@Configuration(proxyBeanMethods = false)
public class SecurityConfiguration {

    @Bean
    public AuthorizeRequestsCustomizer authorizeRequestsCustomizer() {
        return new AuthorizeRequestsCustomizer() {

            @Override
            public void customize(AuthorizeHttpRequestsConfigurer<HttpSecurity>.AuthorizationManagerRequestMatcherRegistry registry) {
                // Druid 监控
                registry.requestMatchers("/druid/**").permitAll();
                // Spring Boot Actuator 的安全配置
                registry.requestMatchers("/actuator").permitAll()
                        .requestMatchers("/actuator/**").permitAll();
                // RPC 服务的安全配置
                registry.requestMatchers(ApiConstants.PREFIX + "/**").permitAll();
            }

        };
    }

}
```
12. 新增启动类
```java
package cn.iocoder.yudao.module.<业务名>;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

/**
 * 项目的启动类
 *
 * @author 芋道源码
 */
@SpringBootApplication
public class <业务名>ServerApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoServerApplication.class, args);
    }

}

```
13. 在 `resources` 目录下，新建配置文件 application.yaml 和其他环境配置文件，注意需要修改如下信息：
	* spring.application.name
	* spring.server.port
	* spring.datasource
	* spring.redis
	* spring.cloud.nacos
	* spring.minio
14. 打开 Maven 菜单，点击刷新按钮，让引入的 Maven 依赖生效


## 一键改包
1. 打开 yudao-gateway/test/ProjectReactor.class
2. 填写 `groupIdNew`、`artifactIdNew`、`packageNameNew`、`titleNew` 属性。
```java
//ProjectReactor.class
private static final String GROUP_ID = "cn.iocoder.cloud";  
private static final String ARTIFACT_ID = "yudao";  
private static final String PACKAGE_NAME = "cn.iocoder.yudao";  
private static final String TITLE = "芋道管理系统";
```
3. 运行测试方法
4. mavern打包package
5. 数据库重新导入sql文件


## 校验配置
### token校验

*  application.yaml
```java
yudao:
    security:
        permit-all_urls:
            - /admin-ui/**
```

*  注解
```java
//免校验
@PermitAll
//免校验配置中指定接口需要校验
@PreAuthenticated
```

### 租户校验

*  注解
```java
//免校验
@TenantIgnore
```

## 自定义规则

* 抽象类 AuthorizeRequestsCustomizer

## 三方登录对接平台

JustAuth