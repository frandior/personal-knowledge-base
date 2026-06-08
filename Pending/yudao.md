# yudao配置

## 免登陆配置

*   application.yaml


```java
yudao:
    security:
        permit-all_urls:
            - /admin-ui/**
```

*  注解
```java
@permitAll
```


## 校验登录

*  注解
```java
@PreAuthenticated
```

## 自定义规则

* 抽象类 AuthorizeRequestsCustomizer

## 三方登录依赖

JustAuth