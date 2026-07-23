# 整体架构

```mermaid
graph LR
    D[分布式日志服务<br/>📄📄📄📄]
    subgraph A1[系统监控<br/>链路追踪<br/>]
       
        B1[注册中心<br/>📝]
            
        B2[配置中心<br/>⚙️]
        subgraph C[服务集群]
            C1[服务]
            C2[服务]
            C3[服务]
            C4[服务]
            C5[服务]
            C6[服务]
            C7[服务]
            C8[服务]
            C9[服务]
        end
        
        subgraph E[存储服务]
            E1[分布式缓存]
            E2[分布式搜索]
            E3[数据库]
            E4[数据库]
            E5[数据库]
        end
        H[服务网关]--->C
    end
    subgraph CI/CD及基础设施
        F1[<img src='https://avatars.githubusercontent.com/u/2520748?s=200&v=4' width='20'/> Jenkins]
        G1[<img src='https://raw.githubusercontent.com/kubernetes/kubernetes/master/logo/logo.png' width='20'/> Kubernetes]
        G2[<img src='https://raw.githubusercontent.com/docker-library/docs/c350af05d3fac7b5c3f6327ac82fe4d990d8729c/docker/logo.png' width='20'/> Docker]
        G3[RANCHER]
    end
    %% 左侧内部连接
    A1 --> D

    B1 --> C
    B2 --> C

    C --> E1
    C --> E2
    
    
    E1 --> E3
    E1 --> E4
    E1 --> E5
    
    %% 左右两侧连接
    A1 ---> F1
    %% 右侧内部连接
    F1 --> G1
    F1 --> G2
    F1 --> G3
    
    %% 样式定义
    classDef leftBlock fill:#f0f0f0,stroke:#333,stroke-width:1px
    classDef rightBlock fill:#ffe6cc,stroke:#333,stroke-width:1px
    classDef service fill:#cce5ff,stroke:#333,stroke-width:1px
    classDef infra fill:#d4edda,stroke:#333,stroke-width:1px
    
    class A1,A2,B1,B2,B1_1,B1_2,B2_1,B2_2,D1 leftBlock
    class C1,C2,C3,C4,C5,C6,C7,C8,C9 service
    class E1,E2,E3,E4,E5 infra
    class F1,G1,G2,G3 rightBlock
    

```

## 请求工具

### restTemplate

```java
@SpringBootApplication
public class OrderApplication {

    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

```java
@Service
public class OrderService {
    @Autowired
    private OrderMapper orderMapper;
    @Autowired
    private RestTemplate restTemplate;
    public Order queryOrderById(Long orderId) {
        // 1.查询订单
        Order order = orderMapper.findById(orderId);
        // 2.查询用户
        String url = "http://localhost:8081/user/" + order.getUserId();
        User user = restTemplate.getForObject(url, User.class);
        // 3.完成用户信息封装到订单中
        order.setUser(user);
        // 4.返回
        return order;
    }
}
```

### Feign

> feign-api

*   配置

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

*   注册客户端

```java
<!--com.hd.clients.UserClient.interface>
@FeignClient("userservice")
public interface UserClient {
    @GetMapping("/user/{id}")
    User findById(@PathVariable Long id);
}
```

*   安装客户端到maven

```shell
mvn clean install -pl feign-api -am
```

> 其他模块配置

```xml
<dependency>
    <groupId>io.github.openfeign</groupId>
    <artifactId>feign-httpclient</artifactId>
</dependency>
<dependency>
    <groupId>cn.itcast.demo</groupId>
    <artifactId>feign-api</artifactId>
    <version>1.0</version>
</dependency>
```

```java
@MapperScan("cn.itcast.order.mapper")
@SpringBootApplication
@EnableFeignClients(clients = {UserClient.class})
public class OrderApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }
}
```

```YAML
feign:
  client:
    config:
      # 默认配置，也可以是服务 userservice
      default:
        logger-level: none
  httpclient:
    enabled: true
    max-connections: 200
    max-connections-per-route: 50
```

## Ribbon负载均衡

*   RoundRobinRule：简单轮询
*   RandomRule：随机
*   ZoneAvoidanceRule：默认轮询

```yaml
userservice:
    ribbon:
        NFLoadBalanceRuleClassName:com.netflix.loadbalancer.RandomRule
```

### 饥饿加载

```YAML
ribbon:
    eager-load:
        enabled:true
        clients:
            - userservice
```

## nacos

> 同集群优先
> 中台可控制权重，适用于发布
> 命名空间会隔离服务，导致不能访问

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-alibaba-dependencies</artifactId>
    <version>2.2.5.RELEASE</version>
    <type>pom</type>
    <scope>import</scope>
</dependency>
```

```YAML
spring:
  application:
    name: orderservice
  cloud:
    nacos:
      server-addr: 172.31.101.37:8848
      # 集群属性
      discovery:
        cluster-name: SH
        namespace: hodo
        # 是否是临时实例
        ephemeral: false
userservice:
  ribbon:
    NFLoadBalancerRuleClassName: com.alibaba.cloud.nacos.ribbon.NacosRule
```

```java
// localhost 改成 application.name
String url = "http://userservice/user/" + order.getUserId();
```

### nacos 热更新配置

*   在Nacos中添加配置文件
    *   Data ID: userservice-dev.yaml
    *   配置格式: YAML
    *   配置内容:
        pattern:
        dateformat: yyyy-MM-dd HH\:mm\:ss
*   在微服务中引入nacos的config依赖

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
</dependency>
```

*   在微服务中添加bootstrap.yaml

```YAML
spring:
  application:
    name: userservice
  profiles:
    active: dev
  cloud:
    nacos:
      server-addr: 172.31.101.37:8848
      config:
        file-extension: yaml
```

*   自动刷新配置

```java
@Data
@Component
@ConfigurationProperties(prefix = "pattern")
public class PatternProperties{
    private String dateformat;
}
```

> 配置优先级

\<application.name>-\<profiles.active>.\<cloud.nacos.config.file-extension> > \<application.name>.\<cloud.nacos.config.file-extension> > application.yaml

## Gateway网关

*   新建gateway模块
*   配置

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway</artifactId>
</dependency>
```

*   搭建网关服务

```YAML
server:
    port: 10010
spring:
    application:
        name: gateway
    cloud:
        nacos:
            server-addr:localhost:8848 #nacos地址
        gateway:
            routes:
                - id: user-service #路由标示，必须唯一，可以用应用名
                  uri: lb://userservice #路由的目标地址，可以用应用名
                  predicates: # 路由断言，判断请求是否符合规则
                    - Path=/user/** #路径断言，@RequestMapping配置的统一路径 或 Rpc的ApiConstants的PREFIX
                #  filters:
                #    - AddRequestHeader=<key>,<value>
                - id:order-service
                  uri: lb://orderservice
                  predicates:
                    - Path=/order/**
            # 默认过滤器
            default-filters:
                - AddRequestHeader=<key>,<value>
```

> 路由断言工厂 Route Predicate Factory

| 名称         | 说明                | 示例                                                                                                       |
| ---------- | ----------------- | -------------------------------------------------------------------------------------------------------- |
| After      | 是某个时间点后的请求        | - After=2037-01-20T17:42:47.789-07:00\[America/Denver]                                                   |
| Before     | 是某个时间点之前的请求       | - Before=2031-04-13T15:14:47.433+08:00\[Asia/Shanghai]                                                   |
| Between    | 是某两个时间点之前的请求      | - Between=2037-01-20T17:42:47.789-07:00\[America/Denver], 2037-01-21T17:42:47.789-07:00\[America/Denver] |
| Cookie     | 请求必须包含某些cookie    | - Cookie=chocolate, ch.p                                                                                 |
| Header     | 请求必须包含某些header    | - Header=X-Request-Id, \d+                                                                               |
| Host       | 请求必须是访问某个host（域名） | - Host=**.somehost.org,**.anotherhost.org                                                                |
| Method     | 请求方式必须是指定方式       | - Method=GET,POST                                                                                        |
| Path       | 请求路径必须符合指定规则      | - Path=/red/{segment},/blue/\*\*                                                                         |
| Query      | 请求参数必须包含指定参数      | - Query=name, Jack或者- Query=name                                                                         |
| RemoteAddr | 请求者的ip必须是指定范围     | - RemoteAddr=192.168.1.1/24                                                                              |
| Weight     | 权重处理              |                                                                                                          |

> 过滤器工厂

| 名称                   | 说明             |
| -------------------- | -------------- |
| AddRequestHeader     | 给当前请求添加一个请求头   |
| RemoveRequestHeader  | 移除请求中的一个请求头    |
| AddResponseHeader    | 给响应结果中添加一个响应头  |
| RemoveResponseHeader | 从响应结果中移除有一个响应头 |
| RequestRateLimiter   | 限制请求的流量        |
| ...                  |                |

*   配置全局过滤器

```java
//执行顺序
@Order(-1)
@Component
public class AuthorizeFilter implements GlobalFilter {
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        //1 1.获取请求参数
        MultiValueMap<String, String> params = exchange.getRequest().getQueryParams()
        //2.获取authorization参数
        String auth = params.getFirst("authorization"); 
        //3.校验
        if("admin".equals(auth)){
            // 放行
            return chain.filter(exchange);
        }
        //4.拦载
        //4.1.禁止访问
        exchange.getResponse().setStatusCode(HttpStatus.FORBIDDEN);
        //4.2.结束处理
        return exchange.getResponse().setComplete();
    }
}
```

> 过滤器执行顺序

defaultFilter -> 路由过滤器 -> GlobalFilter

每种过滤器内部配置按书序执行

*   配置跨域

```yaml
spring:
    cloud:
        gateway:
            globalcors: # 全局的跨域处理
                add-to-simple-url-handler-mapping:true # 解决options请求被拦截问题
                    corsConfigurations:
                        '[/**]': # 匹配的请求规则
                            allowedOrigins: # 允许哪些网站的跨域请求
                                - "http://localhost:8090"
                                - "http://www.leyou.com"
                            allowedMethods: # 允许的跨域ajax的请求方式
                              -  "GET"
                              - "POST"
                              - "DELETE"
                              - "PUT"
                              - "OPTIONS"
                            allowedHeaders: "*" # 允许在请求中携带的头信息
                            allowCredentials: true # 是否允许携带cookie
                            maxAge: 360000 # 这次跨域检测的有效期
```

