[TOC]

# 入门

## 准备模板

1.修改pom.xml的artifactId
2.删除name和description

## 配置

> application.properties(权限最该)

    server.port = 8848
    logging.level.root = info/debug/error/warn

> application.yml

    server:
        portL 8848

> application.yaml

    server:
        portL 8848

### 读取YAML

> 引用

```yaml
country: China
likes:
    - ganme
    - music
```

```java
public class bookController{
    @value("${country}");
    private String country;
    @value("${likes[1]}");
    private String like;
}
```

> 引用变量

```yaml
baseDir: C:\win10
tempDir: ${baseDir}\temp
```

> 使用引号，可以使用转义字符

```yaml
baseDir: C:\win10
tempDir: "${baseDir}\temp \t \t2"
```

> 引用全数据

```java
public class bookController{
    @Autowired
    private Environment env;
    public Void run(){
        System.out.println(env.getProperty("tempDir"));
    } 
}
```

> 配置类

```yaml
datasource:
    driver:
    url:
    useranme:
    password:
```

```java
@Component
@ConfigurationProperties("datasource")
public class MyDataSource{
    private String driver;
    private String url;
    private String useranme;
    private String password;
}
```

### lombok

*   @Data 注册getter和setter方法
*   @NoArgsConstructor和@AllArgsConstructor 注册无参和全参构造

### mybatis plus

*   新建module只要 SQL>mysql
*   [maven官网查找mybatis plus](https://mvnrepository.com/)
*   resources/application.yaml 配置数据库信息
*   `public interface AccountDao  extends BaseMapper<Account>`
*   accountDao.查询方法

#### 配置

*   id-type 主键自增
*   log-impl sql执行日志

```yaml
mybatis-plus:
    global-config:
        db-config:
            id-type: auto
    configuration:
        log-impl : org.apache.ibatis.logging.stdout.StdOutImpl
```

#### 实现dao层

```java
<!--com.hd.dao.AccountDao-->
@Mapper
public interface AccountDao extends BaseMapper<Account> { }
```

#### 实现service层

```java
<!--com.hd.service.IAccountService-->
public interface IAccountService extends IService<Account> {}
```

```java
<!--com.hd.service.impl.AccountServiceImpl-->
public class AccountServiceImpl extends ServiceImpl<AccountDao, Account> implements IAccountService {}
```

#### 实现表现层

```java
<!--com.hd.controller.AccountController-->
@RestController
@RequestMapping("/accounts")
public class AccountController {
    @Autowired
    private IAccountService accountService;
    
    @GetMapping("{id}")
    public Account getById(@PathVariable Integer id) {
        return accountService.getById(id);
    }
    @PostMapping
    public Boolean save(@RequestBody Account account) {
        return accountService.save(account);
    }
}
```

##### 分页

*   配置拦截器
*   新建page对象查询

```java
<!--com.hd.dao.AccountDaoTestCase>
@Test
void testGetPage(){
    IPage page = new Page(1,5);
    accountDao.selectPage(page,null);
    System.out.println(page.getPages());
}
```

```java
<!--com.hd.service.AccountServiceTestCase>
@Test
void testGetPage() {
    IPage<Account> page = new Page<>(1,5);
    accountService.page(page);
}
```

```java
<!--com.hd.config.MPconfig-->
@Configuration
public class MPconfig {
    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        interceptor.addInnerInterceptor(new PaginationInnerInterceptor());
        return interceptor;
    }
}

```

##### 条件查询

*   执行判断条件
*   对象的哪个属性
*   传入值

```java
<!--com.hd.dao.AccountDaoTestCase>
@Test
void testGetBy(){
    String name = "奔";

    LambdaQueryWrapper<Account> lqw = new LambdaQueryWrapper<>();
    lqw.like(Strings.isEmpty( name) ,Account::getName,name);
    accountDao.selectList(lqw);
}
```

## 部署

### maven打包

*   clean
*   跳过test
*   package
*   项目target文件夹中找到jar包
*   上传到服务器
*   nohub java -jar 包名 > server.log 2>&1 &
*   ps -ef | grep "java -jar"
*   kill -9 \<pid>

### 临时属性

> 用于替换配置属性,多个空格分割

```shell
java -jar springboot.jar --server.port=80 --server.其他属性
```

```java
<!--aplication.java-->
publick static void main(String args){
    //args 为传入的临时参数
    SpringApplication.run(aplication.class,args)
}
```

### 配置权重

> 开发包内

    - resources
        - config
            - application.yaml //最低配置
        - application.yaml //中下配置

> jar包同层

    - xxxx.jar
    - application.yaml //中上配置
    - config
        - application.yaml //最高配置

### 指定配置文件

> 指定文件名称

```shell
--spring.config.name=<配置文件名称>
```

> 指定文件路径,后者覆盖前者

```shell
--spring.config.location=classpath:/<文件名称>,classpath:/<文件名称>
```

### 多环境开发

```yaml
<!--application.yaml-->
spring:
    profiles:
        active:@profile.active@
         group:
            "dev":devDB,devMVC
            "test":testDB,testMVC
            "prod":prodDB,prodMVC
```

    <!--application-prod.yaml-->
    server:
        port:80

```yaml
<!--application-test.yaml-->
server:
    port:81
```

```yaml
<!--application-dev.yaml-->
server:
    port:82
```

```xml
<!--pom.xml-->
<profiles>
    <profile>
        <id>env_dev</id>
        <properties>
            <profile.active>
                dev
            </profile.active>
        </properties>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
    </profile>
    <profile>
        <id>env_test</id>
        <properties>
            <profile.active>
                test
            </profile.active>
        </properties>
    </profile>
    <profile>
        <id>env_prod</id>
        <properties>
            <profile.active>
                prod
            </profile.active>
        </properties>
    </profile>
</profiles>
```

    - application.yaml
    - aplication-dev.yaml
    - aplication-devDB.yaml
    - aplication-devMVC.yaml
    - aplication-test.yaml
    - aplication-prod.yaml

### 日志

```yaml
<!--application.yaml-->
logging:
    group:
        business:com.hd.controller,com.hd.service,com.hd.dao
        package:com.hd.pk
    level:
        root:info
        business:warn
    pattern:
        console:"%d %clr(%5p) --- [%16t] %clr(%-40.40c){cyan} : %m %n"
    file:
        name:server.log
    logback:
        rollongpolicy: 
            max-file-size: 4KB
            file-name-pattern:server.%d{yyyy-MM-dd}.%i.log
```

> 日志注解

```pom.xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
</dependency>
```

```java
@Slf4j
public class 类 {
    public void todo{
        log.debug("debug")
        log.info("info")
        log.warn("warn")
        log.error("error")
    }
}
```

### 热部署

*   配置坐标

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
</dependency>
```

*   Build Project

#### 配置

*   Settings > Build,Execution,Deployment > Compiler > Build project automatically
*   ctrl + alt + shift + / 打开 Maintenance > Registry > compiler.automake.allow\.when.app.running

> 自定义范围

```yaml
<!--application.yaml>
spring:
    devtools:
        restart:
            exclude: public/**,static/**
            enabled: false
```

> 系统级修改

```java
<!--aplication.java-->
publick static void main(String args){
    //args 为传入的临时参数
    System.setProperty("spring.devtools.restart.enabled","false")
    SpringApplication.run(aplication.class);
}
```

### 第三方Bean属性绑定

```java
<!--com.hd.config.-->
@ConfigurationProperties(prefix = "servers")
@Data
public class serverConfig {
    private String ip-address;
    private int port;
    private long timeout;
    //时间单位
    @DurationUnit(ChronoUnit.HOURS);
    private Duration serverTimeOut;
    //存储空间单位
    @DataSizeUnit(DataUnit.MEGABYTES);
    private DataSize dataSize;
}
```

```yaml
servers:
  ip-address: localhost
  port: 8080
  timeout: 5000
  serverTimeOut: 3
  dataSize: 10
```

#### 数据校验

*   配置validation-api和hibernate-validator坐标

```pom.xml
<dependency>
    <groupId>javax.validation</groupId>
    <artifactId>validation-api</artifactId>
</dependency>
<dependency>
    <groupId>org.hibernate.validator</groupId>
    <artifactId>hibernate-validator</artifactId>
</dependency>
```

*   开启校验，配置规则

```java
<!--com.hd.config.-->
@ConfigurationProperties(prefix = "servers")
@Data
@Validated
public class serverConfig {
    private String ip-address;
    @Max(value = 8888,message = "最大值不能超过8888")
    @Min(value = 8000,message = "最小值不小于8000")
    private int port;
    private long timeout;
    //时间单位
    @DurationUnit(ChronoUnit.HOURS);
    private Duration serverTimeOut;
    //存储空间单位
    @DataSizeUnit(DataUnit.MEGABYTES);
    private DataSize dataSize;
}
```

#### 添加临时测试配置

> 覆盖原配置

```yaml
<!--application.yaml-->
test:
  prop:10
```

```java
<!--test-->
@SpringBootTest(properties = {"test.prop=9"})
public class PropertiesAndArgsTest {
    @Value("${test.prop}")
    private String prop;
    @Test
    void testProperties(){
        System.out.println(prop);
    }
}
```

```java
<!--test-->
@SpringBootTest(args = {"--test.prop=8"})
public class PropertiesAndArgsTest {
    @Value("${test.prop}")
    private String prop;
    @Test
    void testProperties(){
        System.out.println(prop);
    }
}
```

> 添加配置类

```java
<!--test.java.com.hd.congfig.MsgConfig.java-->
@Configuration
public class MsgConfig{
    @Bean
    public String msg(){
        return "msg"
    }
}
```

```java
<!--test.java.com.hd.ConfigurationTest.java-->
@springBootTest
@Import({MsgConfig.class})
public class ConfigurationTest{
    @Autowired
    private String msg;
    @Test
    void testConfigurationTes(){
        System.out.println(msg);
    }
}
```

#### 单元测试

```yaml
<!--application.yaml-->
testcase:
    account:
        id:${random.int}
        name: ${random.value}
        money: ${random.long)
```

```java
<!--test.java.com.hd.domain.java-->
@component
@Data
@configurationProperties("testcase.account")
public class AccountTest{
    @Autowired
    private int id;
    private String name;
    private int money;
}
```

```java
<!--test.java.com.hd.controllerTest.java-->
@springBootTest
@Transactional //回滚测试数据
public class controllerTest{
    @Autowired
    private AccountService accountService;
    @Autowired
    private AccountTest accountTest;
    void testSave(){
        accountService.save(accountTest);
    }
}
```

```java
<!--test.java.com.hd.webTest.java-->
@springBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_POER)
@AutoConfigureMockMvc
public class webTest{
    @Autowired
    private AccountTest accountTest;
    @Test
    public void testJson(@Autowired MockMvc mvc) throws Exception {
        MockHttpServletRequestBuilder builder = MockMvcRequestBuilders.get("/accounts");
        ResultActions action = mvc.perform(builder);
        //匹配执行结果(是否预期值)
        //定义执行结果匹配器
        ContentResultMatchers content = MockMvcResultMatchers.content();
        //定义预期执行结果
        ResultMatcher result = content.json(accountTest.toString());
        //使用本次真实执行结果与预期结果进行比对
        action.andExpect(result);
    }
}
```

### Redis整合

### MongoDB整合

### ES 全文搜索引擎整合

## 测试方法生命周期

> setup:运行前
> tearDown:运行后

```java
@SpringBootTest
class SpringbootRedisApplicationTests {
    @BeforeEach
    void setUp() {}
    @AfterEach
    void tearDown() {}
}
```

## 缓存
### @Cachable

```pom.xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
```

```java
<!--com.hd.SpringBootApplication>
@SpringBootApplication
@EnanleCaching
public class SpringBootApplication{
    public static void main(String[] args){
        SpringApplication.run(SpringBootApplication.class,args);
    }
}
```

```java
<!--com.hd.service.impl.AccountServiceImpl>
@Service
public class AccountServiceImpl extends ServiceImpl<AccountDao, Account> implements IAccountService {
    @Autowired
    private AccountDao accountDao;
    @override
    @Cachable(value="cacheSpace",key="#id")
    public Account getById(Integer id){
        return accountDao.selectById(id)
    }
}
```

> @Cachput 存

```java
<!--com.hd.service.impl.AccountServiceImpl>
@Service
public class AccountServiceImpl extends ServiceImpl<AccountDao, Account> implements IAccountService {
    @Autowired
    private CodeUtils codeUtils;
    @override
    @Cachput(value="cacheSpace",key="#tele")
    public String sendCodeSMS(string tele){
        String code = codeUtils.generator(tele);
        return code;
    }
}
```

> @Cachput 取

```java
<!--com.hd.service.impl.AccountServiceImpl>
@Service
public class AccountServiceImpl extends ServiceImpl<AccountDao, Account> implements IAccountService {
    @override
    @Cachput(value="cacheSpace",key="#tele")
    public String getCode(string tele){
        return null;
    }
}
```

### Caffeine
```java
Cache<String,String> cache = Caffeine.newBuilder().build();
// 存数据
cache.put(<key>,<value>);

// 取数据 没有则返回null
String <value> = cache.getIfPresent(<key>);

// 取数据 没有则查询数据库
String <value> = cache.get(<key>,key->{
	//todo
})
// 删数据
cache.invalidate(<key>);
```
> 驱逐策略：当缓存元素过期时，会等到一次读或写操作后，或者在空闲时间完成对失效数据的驱逐
*  设置缓存数量上限
```java
// 只能存 n 条
Cache<String,String> cache = Caffeine.newBuilder().maximumSize(<n>).build();
```
*  设置缓存有效时间
```java
Cache<String,String> cache = Caffeine.newBuilder().expireAfterWrite(Duration.ofSeconds(<秒数>)).build();
```
*  配置文件

```java
// Config/CaffeineConfig

@Configuration
public class CaffeineConfig{
	@Bean
	public Cache<long,Item> itemCache(){
		return Caffeine.newBuilder().initialCapacity(100).maximumSize(10_000).build();
	}
	@Bean
	public Cache<long,Stock> stockCache(){
		return Caffeine.newBuilder().initialCapacity(100).maximumSize(10_000).build();
	}
}
```
### ehcache

```xml
<!--pom.xml-->
<dependency>
    <groupId>net.sf.ehcache</groupId>
    <artifactId>ehcache</artifactId>
</dependency>
```

```yaml
<!--application.yaml-->
spring:
    cache:
        type: ehcache
        ehcache:
            config: ehcache.xml
```

```xml
<!--resource/ehcache.xml-->
<?xml version="1.0" encoding="UTF-8"?>
<ehcache xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://ehcache.org/ehcache.xsd" updateCheck="false">
    <diskStore path="D:\ehcache" />
    <defaultCache eternal="false" diskPersistent="false" maxElementsInMemory="10ee" overflowToDisk="false" timeToIdleSeconds="6e" timeToLiveSeconds="6e" memoryStoreEvictionPolicy="LRU" />
    
    <cache name="sms" eternal="false" diskPersistent="false" maxElementsInMemory="10ee" overflowToDisk="false" timeToIdleSeconds="6e" timeToLiveSeconds="6e" memoryStoreEvictionPolicy="LRU"/>
</ehcache>
```

### 数据淘汰策略

*   LRU 距离上次访问时间最长的
*   LFU 同时间内访问次数最少的
*   TTL 最接近过期的
*   Random 随机

### redis（通用）

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

```yaml
spring:
    cache:
      type: redis
      redis:
        # 刷新间隔
        time-to-live: 10s 
        # 是否使用前缀
        use-key-prefix: true
        # 前缀内容
        key-prefix: sms
        # 是否缓存空值
        cache-null-values: false
    redis:
      host: 
      port: 6379
      password: 
```

### JetCache （编程过程，切换方式）

> 组合本地和远程缓存方案

#### 远程方案

> cacheType = CacheType.REMOTE

```xml
<dependency>
    <groupId>com.alicp.jetcache</groupId>
    <artifactId>jetcache-starter-redis</artifactId>
    <version>2.6.2</version>
</dependency>
```

```yaml
jetcache:
    # 统计规定时间内各空间命中数
    statIntervalMinutes:1
    remote:
      default:
        type:redis:
        host: 
        port: 6379
        password:
        keyConvertor:fastjson
        valueEncode: java
        valueDecode: java
        poolConfig:
            maxTotal: 50
      code:
        type:redis:
        host: 
        port: 6379
        password:
        keyConvertor:fastjson
        valueEncode: java
        valueDecode: java
        poolConfig:
            maxTotal: 50
```

    <!--com.hd.SpringBootApplication>
    @SpringBootApplication
    @EnanleCreateCacheAnnotaion
    public class SpringBootApplication{
        public static void main(String[] args){
            SpringApplication.run(SpringBootApplication.class,args);
        }
    }

```java
@Data
public class SMS implements Serializable{}
```

```java
<!--com.hd.service.impl.AccountServiceImpl>
@Service
public class SMStServiceImpl extends ServiceImpl<SMSDao, SMS> implements SMSService {
    @CreateCache(name="sms_"，expire = 3600, timeUnit = TimeUnit.SECINDS,cacheType = CacheType.LOCAL)
    private Cache<String, String> jetCache;
    @CreateCache(area="code",name="code_"，expire = 3600, timeUnit = TimeUnit.SECINDS)
    private Cache<String, String> jetCache;
    
    @override
    public String sendSMS(string tele){
        String code = codeUtils.generator(tele);
        jetCache.put("tele", code)
        return code;
    }
    @override
    public String getCode(string tele){
        String code = jetCache.get(tele);
        return code;
    }
}
```

#### 本地方案

> cacheType = CacheType.LOCAL

```yaml
jetcache:
    local：default
        type:linkedhashmap
        keyConvertor:fastjson
        # 缓存数据量
        limit：100
```

#### 本地+远程

> cacheType = CacheType.BOTH

#### 方法缓存

    <!--com.hd.SpringBootApplication>
    @SpringBootApplication
    @EnanleCreateCacheAnnotaion
    # 开启方法注解缓存
    @EnableMethodCache(basePackages = "com.hd")
    public class SpringBootApplication{
        public static void main(String[] args){
            SpringApplication.run(SpringBootApplication.class,args);
        }
    }

```java
<!--com.hd.service.impl.AccountServiceImpl>
@Service
public class SMStServiceImpl extends ServiceImpl<SMSDao, SMS> implements SMSService {
    @override
    //更新缓存
    @CacheUpdate(name="code_",key="#tele",value="#code")
    public String sendSMS(string tele){
        //todo
        return code;
    }
    @override
    # 从缓存中查询
    @Cached(name="code_",key="#tele",expire = 3600)
    # 定时查询数据库
    @CacheRefreh(refresh = 3000)
    public String getCode(string tele){
        //todo
        return code;
    }
    @override
    //设为过期
    @CachedInvalidate(name="code_",key="#tele")
    public boolean deleteCode(string tele){
        //todo
        return true;
    }
}
```

### j2cahce

> 性能最强，两级缓存

## 定时任务

*   开启定时任务

```
    <!--com.hd.SpringBootApplication>
    @SpringBootApplication
    //开启定时任务
    @EnanleScheduling
    public class SpringBootApplication{
        public static void main(String[] args){
            SpringApplication.run(SpringBootApplication.class,args);
        }
    }
```

*   配置执行周期 "秒 分 时 天 月 周 年"

```java
@Component
public class <类名>{
    @Scheduled(cron = "<时间表达式>")
    public void print(){
        // todo...
    }
}
```

*   相关配置

```yaml
spring:
    task：
        scheduling：
            # 任务调度线程池大小 默认1
            pool:
                size:1
            # 线程名称
            thread-name-prefix: ssm_
            shutdown:
                # 线程池关闭时等待所有任务完成
                await-termination:false
                # 调度线程关闭前最大等待时间
                await-termination-period:10s
```

> xxl-job

## 邮箱

```xml
<dependency>
    <groupId>com.alicp.jetcache</groupId>
    <artifactId>jetcache-starter-redis</artifactId>
    <version>2.6.2</version>
</dependency>
```

```yaml
spring:
    mail:
        host: smtp.163.com
        username: 15261663883@163.com
        password: ZRZxApLFRsrgE4Ta
```

```java
@Service
public class SendMailServiceImpl implements ISendMailService {
    @Autowired
    private JavaMailSender javaMailSender;
    @Override
    public void sendMail() {
        SimpleMailMessage message = new SimpleMailMessage();
        message.setFrom("15261663883@163.com");
        message.setTo("guojiahao@hongdou.com");
        message.setSubject("测试邮件");
        message.setText("这是一封测试邮件");

        javaMailSender.send(message);
    }
    public void sendMultiMail() throws MessagingException {
        try {
            MimeMessage message = javaMailSender.createMimeMessage();
            MimeMessageHelper helper = new MimeMessageHelper(message,true);
            helper.setFrom("15261663883@163.com");
            helper.setTo("guojiahao@hongdou.com");
            helper.setSubject("测试邮件附件");
            helper.setText("<span style='color:red'>这是一封测试邮件</span>",true);
            helper.addAttachment("AI在工作中的应用.txt", new File("C:\\Users\\Administrator\\Desktop\\AI在工作中的应用.txt"));
            helper.addAttachment("补全二维码.png", new File("C:\\Users\\Administrator\\Desktop\\人员信息二维码\\补全二维码.png"));
            javaMailSender.send(message);
        } catch (MessagingException e) {
            throw new RuntimeException(e);
        } catch (MailException e) {
            throw new RuntimeException(e);
        }
    }
}
```

## 消息

### JMS

> 规范消息开发的API

### AMQP

> 规范消息传递的格式

### MQTT

> 物联网

#### RabbitMQ

*   配置

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

```yaml
spring:
    rabbitmq:
        host: 10.10.64.114
        port: 5672
        username: admin
        password: admin
```

> direct

*   配置MQ

```java
<!--com.hodo.service.impl.rabbitmq.direct.config.RabbitConfigDirect-->
@Configuration
public class RabbitConfigDirect {
    
    @Bean
    public Queue directQueue() {
        // 新建队列
        return new Queue("direct_queue");
    }
    @Bean
    public Queue directQueue2() {
        // 新建队列
        return new Queue("direct_queue2");
    }
    @Bean
    public DirectExchange directExchange() {
        //新建交换机
        return new DirectExchange("direct_exchange");
    }
    @Bean
    public Binding directBinding(Queue directQueue, DirectExchange directExchange) {
        //绑定关系
        return BindingBuilder.bind(directQueue()).to(directExchange).with("direct_routingKey");
    }
    @Bean
    public Binding directBinding2(Queue directQueue2, DirectExchange directExchange) {
        //绑定关系
        return BindingBuilder.bind(directQueue2()).to(directExchange).with("direct_routingKey2");
    }
}
```

*   生产者

```java
@Service
public class MessageServiceRabbitmqDirectImpl implements IMessageService {

    @Autowired
    private AmqpTemplate amqpTemplate;
    @Override
    public void sendMessage(String id) {
        System.out.println("Rabbitmq Direct Exchange Message: " + id);
        // 生产
        amqpTemplate.convertAndSend("direct_exchange", "direct_routingKey", id);
    }

    @Override
    public String doMessage() {
        return "";
    }
}
```

*   消费者（可配置多个）

```java
<!--com.hodo.service.impl.rabbitmq.direct.listener.MessageListener-->
@Component
public class MessageListener {
    @RabbitListener(queues = "direct_queue")
    public void receiveMessage(String id) {
        System.out.println("Received message: " + id);
    }
}
```

```java
<!--com.hodo.service.impl.rabbitmq.direct.listener.MessageListener2-->
@Component
public class MessageListener {
    @RabbitListener(queues = "direct_queue")
    public void receiveMessage(String id) {
        System.out.println("Received message: " + id);
    }
}
```

> topic

*   配置MQ

```java
<!--com.hodo.service.impl.rabbitmq.topic.config.RabbitTopicConfig-->
@Configuration
public class RabbitTopicConfig {

    @Bean
    public Queue topicQueue() {
        return new Queue("topic_queue");
    }
    @Bean
    public Queue topicQueue2() {
        return new Queue("topic_queue_2");
    }
    @Bean
    public TopicExchange topicExchange() {
        return new TopicExchange("topic_exchange");
    }
    @Bean
    public Binding topicBinding(Queue topicQueue, TopicExchange topicExchange) {
        return BindingBuilder.bind(topicQueue()).to(topicExchange).with("topic.*.id");
    }
    @Bean
    public Binding topicBinding2(Queue topicQueue2, TopicExchange topicExchange) {
        return BindingBuilder.bind(topicQueue2()).to(topicExchange).with("topic.orders.*");
    }
}

```

*   生产者

```java
<!--com.hodo.service.impl.rabbitmq.topic.MessageServiceRabbitmqTopicImpl-->
@Service
public class MessageServiceRabbitmqTopicImpl implements IMessageService {

    @Autowired
    private AmqpTemplate amqpTemplate;
    @Override
    public void sendMessage(String id) {
        System.out.println("Rabbitmq Topic Exchange Message: " + id);
        amqpTemplate.convertAndSend("topic_exchange", "topic.orders.id", id);
    }

    @Override
    public String doMessage() {
        return "";
    }
}
```

*   消费者（可配置多个）

```java
<!--com.hodo.service.impl.rabbitmq.topic.listener-->
@Component
public class MessageListener {
    @RabbitListener(queues = "topic_queue")
    public void receiveMessage(String id) {
        System.out.println("Received message 1: " + id);
    }

    @RabbitListener(queues = "topic_queue_2")
    public void receiveMessage2(String id) {
        System.out.println("Received message 2: " + id);
    }
}
```

## 监控

### spring boot admin

*   配置

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>de.codecentric</groupId>
    <artifactId>spring-boot-admin-starter-server</artifactId>
</dependency>
```

```java
<!--SpringBootApplication.java-->
@SpringBootApplication
@EnableAdminServer
public class SpringBootApplication{
    public static void main(String[] args){SpringBootApplication.run(SpringBootApplication.class,args);}
}
```

*   客户端配置

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>de.codecentric</groupId>
    <artifactId>spring-boot-admin-starter-client</artifactId>
</dependency>
```

```yaml
spring:
    boot:
        admin:
            client:
                url: <监控服务端地址>
management:
    # 开放功能
    endpoint:
        health:
         show-details:always
    # web端显示信息
    endpoints:
        web:
            exposure:
                include:"*"
info:
    appName: @project.artifactId@
    version: @project.version@
    company: <企业名称>
    author: <作者>
```

> 自定义info信息

```java
<!--com.hd.actuator.infoConfig-->
@Component
public class InfoConfig implements InfoContributor{
    @Override
    public void contribute(Info.Builder builder){
        # 新增单条
        builder.withDetail("runTime",System.currentTimeMillis());
        # 批量新增
        Map infoMap = new HashMap();
        infoMap.put("buildTime","2006");
        builder.withDetails(infoMap);
    }
}
```

> 自定义health信息

```java
<!--com.hd.actuator.HealthConfig-->
@Component
public class HealthConfig implements AbstractHealthIndicator{
    @Override
    public void doHealthCheck(Health.Builder builder){
        if(<条件>){
            # 设置状态
            builder.status(Status.UP)
        }else{
            builder.status(Status.DOWN)
        }
    }
}
```

> 自定义性能指标

> 自定义端点

```java
<!--com.hd.actuator.PayEndpoint-->
@Component
@Endpoint(id="pay",enableByDefault = true)
public class PayEndpoint{
    @ReadOperation
    public Object getPay(){
        Map payMap = new HashMap();
        payMap.put("lv1","300");
        payMap.put("lv2","500");
        return payMap;
    }
}
```

## 自动装配

    <!---resources/META-INF/spring.factories->
    org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
        com.hd.config.<配置类>

### 排除依赖

```yaml
spring:
    exclude:
        - <全包名>
        - <全包名>
```

### 自定义starter

*   创建项目
    name：ip-spring-boot-starter
*   配置坐标

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

*   设计配置类

```java
<!--com.hd.properties.java-->
@Component("ipProperties")
@ConfigurationProperties(prefix = "tools.ip")
public class ipProperties{
    /**
     * 日志显示周期
     */
    private Long cycle = 5L;
    /**
     * 是否周期内重置数据
     */
    private Boolean cycleReset = false;
    /**
     * 日志输出模式 detail：详细 simple：极简
     */
    private String model = LogModel.DETAIL.value;
    public enum LogModel{
        DETAIL("detail");
        SIMPLE("simple");
        private String value;
        LogModel(String value){
            this.value = value;
        }
        public String getValue(){
            return value;
        }
    }
}
```

*   业务功能开发

```java
<!--com.hd.service.IpCountService-->
public class IpCountService{
    private Map<String,Integer> ipCountMap = new HashMap<>();
    @Autowired
    private HttpServlrtRequest request;
    public void count(){
        String ipAddress = request.getRemoteAddr();
        if(ipCountMap.containsKey(ipAddress){
            ipCountMap.put(ipAddress,ipCountMap.get(ipAddress) + 1);
        }else{
            ipCountMap.put(ipAddress,1);
        }
    }
    @Autowired
    private IpProperties ipProperties;
    @Scheduled(cron = "0/#{ipProperties.cycle} * * * * ?")
    public void print(){
        //todo...
    }
    public static void main(String[] args){
        new IpCountService().print();
    }
}
```

*   配置拦截器

```java
<!--com.hd.interceptor.ipCountInterceptor-->
public class ipCountInterceptor implements HandlerInterceptor{
    @Autowired
    private IpCountService ipCountService;
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Obejct handler) throws Exception {
        ipCountService.count();
        return true;
    }
}
```

```java
<!--com.hd.interceptor.ipCountInterceptor-->
@Configuration
public class SpringMvcConfig implements WebMvcConfigurer{
    @override
    public void addInterceptors(InterceptorRegistry registry){
        registry.addInterceptor(ipCountInterceptor()).addPathPatterns("/**");
    }
    @Bean 
    public IpCountInterceptor ipCountInterceptor(){
        return new ipCountInterceptor();
    }
}
```

*   自动配置类

```java
<!--com.hd.autoConfiguration.IpAutoConfiguration-->
@EnableScheduling
@import(IpProperties.class)
//导致全包名有前缀tools-ip，无法解析
//@EnableConfigurationProperties(IpProperties.class)
public class IpAutoConfiguration{
    @Bean
    public IpCountService IpCountService(){
        return new IpCountService();
    }
}
```

*   指定配置类



    <!--resources/META-INF/spring.factories-->
    org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
        com.hd.autoConfiguration.IpAutoConfiguration

*   YAML提示

> 导入配置处理器坐标，然后同步maven

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-configuration-processor</artifactId>
</dependency>
```

> 生成`target/classes/META-INF/spring-configuration-metadata.json`,复制到META-INF下,==删除`spring-boot-configuration-processor`坐标，删除target下的 spring-boot-configuration-processor.json==

> 配置hints

```json
{
    "groups":[
        {
            "name":"tools.ip",
            "tyep":"com.hd.properties.IpProperties",
            "sourceType":"com.hd.properties.IpProperties"
        }
    ],
    "IpProperties":[
        {
            "name":"tools.ip.cycle",
            "type":"java.lang.Long",
            "description":"日志显示周期",
            "sourceType":"com.hd.properties.IpProperties",
            "defaultValue":5
        },
        {
            "name":"tools.ip.cycleReset",
            "type":"java.lang.Boolean",
            "description":"是否周期内重置数据",
            "sourceType":"com.hd.properties.IpProperties",
            "defaultValue":false
        },
        {
            "name":"tools.ip.model",
            "type":"java.lang.String",
            "description":"日志输出模式 detail：详细 simple：极简",
            "sourceType":"com.hd.properties.IpProperties",
        }
    ],
    "hints":[
        {
            "name":"tools.ip.mode",
            "values":[
                {
                    "value":"detail",
                    "description":"明细模式."
                },
                {
                    "value":"simple",
                    "description":"极简模式."
                }
            ]
        }
    ]
}
```

*   安装到maven

`clear => install`

*   导入到其他项目,并同步maven

```xml
<dependency>
    <groupId>com.hd</groupId>
    <artifactId>ip-spring-boot-starter</artifactId>
    <version>0.0.1</version>
</dependency>
```

*   配置

```yaml
tools:
    ip:
        cycle: 10
        cycleReset: false
        model: "detail"
```

