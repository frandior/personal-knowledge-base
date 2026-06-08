[TOC]
# Spring配置
## 开发步骤
* pom.xml导入基本包
* 编写Dao接口和实现类
* resources下创建配置文件applicationContext.xml
* 配置UserDaoImpl `<bean id="userDao" class="com.hd.dao.impl.UserDaoImpl"></bean>`
* 使用getBean获取实例 
`ApplicationContext app = new ClassPathXmlApplicationContext("applicationContext. xml")`
`UserDao userDao = (UserDao) app.getBean("userDao")`

## Spring调用逻辑

```mermaid
flowchart TD
    subgraph A["com.itheima.service.UserServiceImpl"]
        A1["UserDao userDao = Spring客户端.getBean(id标识)"]
    end
    A1 --> D1["Spring框架"]
    
    subgraph D[Spring框架]
        D1["读取xml配置文件"]
        D2["根据id标识获得Bean全限定名"]
        D3["通过反射创建Bean对象"]
        D4["返回对象"]
        
        D2 --> D3 --> D4
    end
    F --> E
    D1 --> E --> D2

    
    subgraph E[xml配置文件]
        E1["id标识 = com.itheima.dao.UserDaoImpl"]
    end
    
    D4 --> A1
    
    subgraph F[com.itheima.dao.UserDaoImpl]
        F1["save方法"]
        F2["update方法"]
        F3["...其他方法..."]
    end

```
## Bean配置详细

### scpoe指定对象的作用范围

| 取值范围 | 说明 |
| --- | --- |
| singleton | 单例（默认） |
| prototype | 多例 |
| request | WEB 项目中，Spring创建一个Bean的对象，将对象存入到request域中 |
| session | WEB项目中，Spring创建一个Bean的对象，将对象存入到session域中|
| global session | WEB 项目中，应用在Portlet 环境，如果没有Portlet 环境那么globalSession相当于session |

```xml
<bean id="userDao" class="com.hd.dao.impl.UserDaoImpl" scope="singleton"></bean>
```
### Bean生命周期
* init-method:指定类的初始化方法名称
* destroy-method：指定类的销毁方法名称

### Bean实例化方法
> 无参构造（默认）
> 工厂静态方法

```java
public class StaticFactory{
    public static UserDao getUserDao(){
        return new UserDaoImpl();
    }
}
```

```xml
<bean id="userDao" class="com.hd.dao.impl.StaticFactory" factory-method="getUsderDao"></bean>
```
> 工厂动态方法

```java
public class DynamicFactory{
    public static UserDao getUserDao(){
        return new UserDaoImpl();
    }
}
```

```xml
<bean id="factory" class="com.hd.dao.impl.DynamicFactory"></bean>
<bean id="userDao" factory-bean="factory" factory-method="getUsderDao"></bean>
```

### Bean依赖注入
> set方法

```java
public class UserServiceImpl implenements UserService {
    private UserDao userDao;
    public void setUserDao (UserDao userDao){
        this.userDao = userDao
    }
    public void save(){
        userDao.save()
    }
}
```
```xml
<bean id="userDao"  class="com.hd.dao.impl.UserDaoImpl"></bean>

<bean id="userService" class="com.hd.service.impl.UserServiceImpl">
    <property name="userDao" ref="userDao"></property>
</bean>
或者使用P命名空间
<bean id="userService" class="com.hd.service.impl.UserServiceImpl" p:userDao-ref="userDao"></bean>
```

> 构造方法

```java
public class UserServiceImpl implenements UserService {
    private UserDao userDao;
    public  UserServiceImpl (){}
    public  UserServiceImpl (UserDao userDao){
        this.userDao = userDao
    }
    public void save(){
        userDao.save()
    }
}
```
```xml
<bean id="userDao"  class="com.hd.dao.impl.UserDaoImpl"></bean>
<bean id="userService" class="com.hd.service.impl.UserServiceImpl">
    <constructor-arg name="userDao" ref="userDao"></constructor-arg>
</bean>
```

> ref用于引用数据类型，value用于普通数据类型

```java
public class UserDaoImpl implenements UserDao {
    private Int age;
    private String name;
    public UserServiceImpl (){}
    public UserServiceImpl (String name, Int age){
        this.age = age;
        this.name = name;
    }
}
```
```xml
<bean id="userDao"  class="com.hd.dao.impl.UserDaoImpl">
    <property name="name" value="张三"></property>
    <property name="age" value="18"></property>
</bean>
```
> list用于数组类型

```xml
<bean id="userDao"  class="com.hd.dao.impl.UserDaoImpl">
    <property name="strList">
        <list>
            <value>a</value>
            <value>b</value>
        </list>
    </property>
</bean>
```
> map用于数组类型

```xml
<bean id="user1"  class="com.hd.domain.User">
    <property name="name" value="张三"></property>
    <property name="age" value="18"></property>
</bean>
<bean id="user2"  class="com.hd.domain.User">
    <property name="name" value="李四"></property>
    <property name="age" value="28"></property>
</bean>
<bean id="userDao"  class="com.hd.dao.impl.UserDaoImpl">
    <property name="userMap">
        <map>
            <entry key="u1" value-ref="user1"></entry>
            <entry key="u2" value-ref="user2"></entry>
        </map>
    </property>
</bean>
```
> props用于properties

```xml
<bean id="userDao"  class="com.hd.dao.impl.UserDaoImpl">
    <props name="properties">
        <prop key="p1">1</prop>
        <prop key="p2">2</prop>
    </props>
</bean>
```

### import引入子配置文件

```xml
<beans>
    <import resource="applicationContext-user.xml">
</beans>
```
### 动态加载Bean
```java
public class MyImportSelector from ImportSelector{
    @override
    public String[] selectImports(AnnotationMetadata metadata){
        // 是否有@Configuration注解
        boolean flag = metadata.hasAnnotation("org.springframework.context.annotation.Configuration");
        if(flag){
            return new String[]{<全类名>};
        }
        return new String[]{<全类名>};
    }
}
```
```java
@Configuration
@Import(MyImportSelector.class)
public class SpringConfig{
    
}
```
### BeanDefinition注册
```java
public class MyRegister from ImportBeanDefinitionRegistrar{
    @override
    public void registerBeanDefinitions(AnnotationMetadata metadata, BeanDefinitionRegistry registry){
        BeanDefinition beanDefinition = BeanDefinitionBuilder.rootBeanDefinition(<字节码文件或者全类名>).getBeanDefinition();
        registry.registerBeanDefinition(<类名>，beanDefinition);
    }
}
```
```java
@Configuration
@Import(MyImportSelector.class)
public class SpringConfig{
    
}
```
### Bean注册后处理器
> 第三方类库用于保障Bean类的加载

```java
public class MyPostProcessor implements BeanDefinationRegistryPostProcessor{
    public void postProcessBeanDefinitionRegistry(BeanDefinitionRegistry registry){
        BeanDefinition beanDefinition = BeanDefinitionBuilder.rootBeanDefinition(<字节码文件或者全类名>).getBeanDefinition();
        registry.registerBeanDefinition(<类名>，beanDefinition);
    }
}
```
```java
@Configuration
@Import({...,MyPostProcessor.class,...})
public class SpringConfig{}
```
### Bean加载控制

| 注解 | 说明 |
| --- | --- |
| @ConditionalOnClass(name = "<全包名>") | 加载某个类 |
| @ConditionalOnMissingClass("<全包名>") | 不存在某个类 |
| @ConditionalOnBean(name="类名") | 存在某个类名 |
| @ConditionalOnNotWebApplication | 不存在WEB环境 |
| @ConditionalOnWebApplication | 存在WEB环境 |
| ... | ... |
### Bean依赖属性配置

* @Import导入，解耦强制加载；
* @ConfigurationProperties(prefix = "<配置名>")：加载配置文件；
* @EnableConfigurationProperties(<类文件>.class)：加载这个类后，必须把指定类注册成Bean；

> 多个条件叠加为且

```java
@Components
@ConditionalOnBean(name="类名")
@ConditionalOnWebApplication
public class <类名>{}
```


# Spring配置数据源
## 开发步骤
* 导入数据源坐标和数据库驱动坐标
* 创建数据源对象
* 设置数据源的基本连接数据
* 使用数据源回去连接资源和归还连接资源

### 配置文件
```java
jdbc.driver=com.mysql.jdbc.Driver
jdbc.url=jdbc:mysql://localhost:3306/test
jdbc.username=root
jdbc.password=root
```
### c3p0
```java
//测试手动创建c3p0数据源
public void testl() throws Exception {
    ResourceBundle rb = ResourceBundle.getBundle("jdbc");
    ComboPooledDataSource dataSource = new ComboPooledDataSource();
    dataSource.setDriverClass(rb.getString('jdbc.driver'));
    dataSource.setJdbcUrl(rb.getString('jdbc.url'));
    dataSource.setUser(rb.getString('jdbc.username'));
    dataSource.setPassword(rb.getString('jdbc.password'));
    Connection connection = dataSource.getConnection();
    connection.close();
}
```
### Druid
```java
//测试手动创建 druid数据源
public void test2() throws Exception (
    ResourceBundle rb = ResourceBundle.getBundle("jdbc");
    DruidDataSource dataSource = new DruidDataSource();
    dataSource.setDriverClassName(rb.getString('jdbc.driver'));
    dataSource.setUrl(rb.getString('jdbc.url'));
    dataSource.setUsername(rb.getString('jdbc.username'));
    dataSource.setPassword((rb.getString('jdbc.password'));
    DruidPooledConnection connection = dataSource.getConnection()
    connection.close()
}
```

### spring配置数据源
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www. springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context" xsi:schemaLocation=
http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd http://www. springframework.org/schema/context http://www.springframework.org/schema/context/spring-beans.xsd>
<!--加载resource下的的properties文件-->
    <context:property-placeholder location="classpath:jdbc.properties"/>
    <bean id="dataSource" class="com.mchange.v2.c3p0.ComboPooledDataSource">
        <property name="driverClass" value="${jdbc. driver}"></property>
        <property name="jdbcUrl" value="${jdbc.url}"></property>
        <property name="user" value="${jdbc.username}"></property>
        <property name="password" value="$ {jdbc.password)"></property>
    </bean>
</beans>
```
```java
@Test
//测试Spring容器产生数据源对象
public void test4( throws Exception {
    ApplicationContext app = new ClassPathXmlApplicationContext("applicationContext.xml")
    DataSource dataSource = app. getBean(DataSource.class);
    Connection connection = dataSource.getConnection();
    connection.close()
}
```

# Spring注解
## 原始注解
### 组件扫描
```xml
<context:component-scan base-package="com.hd"></context>
```

| 注解 | 说明 |
| --- | --- |
| @Component | 使用在类上用于实例化Bean |
| @Controller | 使用在web层类上用于实例化Bean |
| @Service | 使用在service层类上用于实例化Bean |
| @Repository | 使用在dao层类上用于实例化Bean |
| @Autowired | 使用在字段上用于根据类型依赖注入 |
| @Qualifier | 结合@Autowired一起使用用于根据名称进行依赖注入 |
| @Resource | 相当于@Autowired+@Qualifier，按照名称进行注入 |
| @Value | 注入普通属性 |
| @Scope | 标注Bean的作用范围 |
| @PostConstruct | 使用在方法上标注该方法是Bean的初始化方法 |
| @PreDestroy | 使用在方法上标注该方法是Bean的销毁方法 |

> @Autowired和@Qualifier

```java
 @Autowired
 @Qualifier("userDao")
 private UserDao userDao;
 public void setUserDao(UserDao userDao){
     this.userDao = userDao
 }
```

> @Resource 

```java
 @Resource(name = "userDao")
 private UserDao userDao;
 public void setUserDao(UserDao userDao){
     this.userDao = userDao
 }
```

> @value 

```java
 @Value("${jdbc.driver}")
 private String driver;
```

> @Scope

```java
 @Scope("singleton")
 public class UserServiceImpl implements UserService{}
```

> @PostConstruct和@PreDestroy

```java
@PostConstruct
public void init(){}
@PreDestroy
public void destory(){}
```



### 新注解

| 注解 | 说明 |
| --- | --- |
| @Configuration | 用于指定当前类是一个Spring配置类，当创建容器时会从该类上加载注解 |
| @ComponentScan | 用于指定 Spring在初始化容器时要扫描的包。作用和在Spring的xml 配置文件中的`<context:component-scan base-package="com.itheima"/>`-样 |
| @Bean | 使用在方法上，标注将该方法的返回值存储到Spring容器中 |
| @PropertySource | 用于加载.properties文件中的配置 |
| @lmport | 用于导入其他配置类 |

> 核心配置类

```java
//com.hd.config.SpringConfiguration
@Configuration
@ComponentScan("com.hd")
@lmport({DataSourceConfiguration.class})
public class SpringConfiguration{
    
}
```
> 子配置类

```java
//com.hd.config.DataSourceConfiguration
@PropertySource("classpath:jdbc.properties")
public class DataSourceConfiguration{
    
    @Value("${jdbc.driver}")
    private String dreiver;
    @Value("${jdbc.url}")
    private String url;
    @Value("${jdbc.username}")
    private String username;
    @Value("${jdbc.password}")
    private String password;
    
    @Bean("dataSource")
    public DataSource getDataSource(){
        ComboPooledDataSource dataSource = new ComboPooledDataSource();
        dataSource.setDriverClass(dreiver);
        dataSource.setJdbcUrl(url);
        dataSource.setUser(username);
        dataSource.setPassword(password);
        return dataSource;
    }
}
```
> 启动

```java
//resources.applicationContext.xml
public class UserController{
    public static void main(String[] args){
        ApplicationContext app = new AnnotationConfigApplicationContext(SpringConfiguration.class)
        UserService userService = app.getBean(UserService.class);
        UserService.save();
        app.close();
    }
}
```

## Spring集成Junit
### 集成步骤
1. 导入spring集成Junit的坐标
2. 使用@Runwith注解替换原来的运行期
3. 使用@contextConfiguration指定配置文件或配置类
4. 使用@Autowired注入需要测试的对象
5. 创建测试方法进行测试

```
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(classes = {SpringConfiguration.class})
public class SpringJunitTest{
    @Autowired
    private UserService userService;
    @Test
    public void test(){
        UserService.save()
    }
}
```

## springMVC数据响应
| 注解 | 说明 |
| --- | --- |
| @RequestMapping | 用于请求地址拦截 |

### @RequestMapping

```java
@RequestMapping(value="quick", method = RequestMethod.POST, params={"参数名"})
```

### ModelAndView
```java
@RequestMapping("/success")
public ModelAndView save(ModelAndView modelAndView){
    modelAndView.addObject("name","value");
    modelAndView.setViewName("success");
    return modelAndView;
}
```
```java
@RequestMapping("/success")
public ModelAndView save(Model model){
    model.addAttribute("name","value");
    return "success";
}
```

### @responseBody
```java
@RequestMapping("/success")
@ResponseBody
public String save(){
    return "返回响应体";
}
```

### 对象转JSON
```xml
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-core</artifactId>
    <version>2.9.0</version>
</dependency>
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.9.0</version>
</dependency>
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-annotations</artifactId>
    <version>2.9.0</version>
</dependency>
```
```java
@RequestMapping("/success")
@ResponseBody
public String save(){
    User user = new User();
    user.setUsername("名字");
    user.setAge(18);
    ObjectMapper objectMapper = new ObjectMapper();
    String json = objectMapper.writeValueAsString(user);
    return json;
}
```

```xml
<!--配置处理器映射器-->
<mvc:annotation-driven/>
```
```java
@RequestMapping("/success")
@ResponseBody
public String save(){
    User user = new User();
    user.setUsername("名字");
    user.setAge(18);
    return json;
}
```
## SpringMVC请求
### get

```java
//http://localhost:8080/success?name=zhangsan&age=18
@RequestMapping("success")
@ResponseBody
public Void save(User user){
   System.out.println(user);
}
```
> @RequestParam 参数映射

* value 接收值
* required Boolean 是否必传
* defaultValue 默认值

```java
//http://localhost:8080/success?name=zhangsan
@RequestMapping("success")
@ResponseBody
public Void save(@RequestParam(value="name", required = false, defaultValue = "lisi") String username){
   System.out.println(username);
}
```

### post
> @RequestBody 当请求为post且content-type为application/json;时可用

```java
@RequestMapping("success")
@ResponseBody
public Void save(@RequestBody List<User> userList){
    System.out.println(userList);
}
```

### 静态资源匹配
```xml
<!--指定资源匹配规则-->
<mvc:resources mapping="/img/**" location="/img/" />
<!--或者-->
<!--Tomcat查找资源-->
<mvc:default-servlet-handler />
```

### 配置全局过滤器
```xml
<!--web.xml-->
<filter>
    <filter-name>CharacterEncodingFilter</filter-name>
    <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
    <init-param>
        <param-name>encoding</param-name>
        <param-value>UTF-8</param-value>
    </init-param>
</filter>
<filter-mapping>
    <filter-name>CharacterEncodingFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

### Restful
* GET    获取资源
* POST   新建资源
* PUT    更新资源
* DELETE 删除资源

```java
//http://localhost:8080/user/success/abc123
@RequestMapping(value="/success/{id}")
@RequestBody
public void save(@PathVariable(value="id") String id){
    System.out.println(id);
}
```

### 格式转换器
```java
public class DateConverter implements Converter<String, Date>{
    public Date convert(String dateStr){
        SimpleDateFormat format = new SimpleDateFormat("yyyy-MM-dd");
        Date date = null;
        try{
            data = format.parse(dateStr);
        }catch(ParseException e){
            e.printStackTrace();
        }
        return data;
    }
}
```

```xml
<bean id="conversionService" class="org.springframework.context.support.ConversionServiceFactoryBean">
    <property>
        <list>
            <bean class="com.itheima.converter.DateConverter"></bean>
        </list>
    </property>
</bean>
<!--配置处理器映射器-->
<mvc:annotation-driven conversion-service="conversionService" />
```

### 请求头信息
> @RequestHeader

* value
* required
```java
@RequestMapping(value="/success")
@RequestBody
public void save(@RequestHeader(value="User-Agent") String ug){
    System.out.println(ug);
}
```
> @CookieValue

* value
* required
```java
@RequestMapping(value="/success")
@RequestBody
public void save(@CookieValue(value="JESSIONID") String jsessionId){
    System.out.println(jsessionId);
}
```

### 文件上传

> 导入fileupload和io坐标

```xml
<!--pom.xml-->
<dependency>
    <groupId>commons-fileupload</groupId>
    <artifactId>commons-fileupload</artifactId>
    <version>1.2.2</version>
</dependency>
<dependency>
    <groupId>commons-io</groupId>
    <artifactId>commons-io</artifactId>
    <version>2.4</version>
</dependency>
```

> 配置文件上传解析器

```xml
<!--spring-mvc.xml-->
<bean id="multipartResolver" class="org.springframework.web.multipart.commons.CommonsMultipartResolver">
    <!--上传文件总大小-->
    <property name="maxUploadsize" value="5242800"/>
    <!--上传单个文件的大小-->
    <property name="maxUploadsizePerFile" value="5242800"/>
    <!--上传文件的编码类型-->
    <property name="defaultEncoding" value="UTF-8"/>
</bean>
```

> 编写文件上传代码

```java
@RequestMapping ("/quick20")
@ResponseBody
public void quick0 (String name, MultipartFile[] uploadFiles) throwsIoException (
    for(MultipartFile multipartFile:uploadFiles){
        //获得文件名称
        String originalFilename = multipartFile.getOriginalFilename();
        //保存文件
        multipartFile.transferTo(new File("路径"+originalFilename);
    }
}
```

## Spring JdbcTemplate

```java
ComboPooledDataSource dataSource = new ComboPooledDaTaSource();
dataSource.setDriverClass("com.mysql.jdbc.Driver");
dataSource.setJdbcUrl("jdbc:mysql://47.122.79.211:3306/Test");
dataSource.setUser("账户");
dataSource.setPassword("密码");
JdbcTemplate jdbcTemplate = new JdbcTemplate();
jdbcTemplate.setDataSource(dataSource);
jdbcTemplate.update("insert into account values(?,?)","tom",5000);
```

### 模板配置
```xml
<!--applicationContext.xml-->
<context:property-placeholder location="classpath:jdbc.properties"/>
<bean id="dataSource" class="com.mchange.v2.c3p0.comboPooledDataSource">
    <property name="driverClass" value="${jdbc.driver}"/>
    <property name="jdbcUrl" value="${jdbc.url}"/>
    <property name="user" value="${jdbc.username}"/>
    <property name="password" value="${jdbc.password}"/>
</bean>
<bean id="jdbcTemplate" class="org.springframeworki.jdbc.core.JdbcTemplate">
    <property name="dataSource" ref="dataSource"/>
</bean>
```

### 数据库操作
> insert

```java
jdbcTemplate.update("insert into account values(?,?)","tom",5000);
```

> update

```java
jdbcTemplate.update("update account set money=? where name=?",5000,"tom");
```

> delete

```java
jdbcTemplate.update("delete from  account where name=?","tom");
```

> query

```java
List<Account> accountList = jdbcTemplate.query("select * from account",new BeanPropertyRowMapper<Account>(Account.class));

Account account = jdbcTemplate.queryForObject("select * from account where name=?",new BeanPropertyRowMapper<Account>(Account.class),"tom");

Long count = jdbcTemplate.queryForObject("select count(*) from account", Long.class);
```

## 包结构
* controller 请求处理
* service 业务逻辑
* dao 存储
* domain 实体
* utils 工具类

## 拦截器

1. 创建拦截器类实现HandlerInterceptor
2. 配置拦截器
3. 测试

> preHandle、postHandler、afterCompletion

```java
<!--com.hodo.interceptor.MyIntercepor-->
public class MyIntercepor implement HandlerInterceptor{
    //方法执行之前
    public booblean preHandle(HttpServletRequest request,HttpServletResponse response,Object handler){
        String param = request.getParameter("param");
        if("yes".equals(param){
            return true;
        }else{
            request.getRequestDispatcher("/error.jsp").forward(request.response);
        }
    }
    //方法执行之后，视图返回之前
    public postHandler(HttpServletRequest request,HttpServletResponse response,Object handler,ModelAndView modelAndView){
        modelAndView.addObject("name","张三");
    }
    //整个流程执行完毕
    public afterCompletion(HttpServletRequest request,HttpServletResponse response,Object handler,Exception ex){

    }
}
```
```xml
<!--spring-mvc.xml-->
<mvc:interceptors>
    <mvc:interceptor>
        <mvc:mapping path="/**/">
        <mvc:exclude-mapping path="/user/login">
        <bean class="com.hodo.interceptor.MyIntercepor" />
    </mvc:interceptor>
</mvc:interceptors>
```

### 执行顺序

> 多个拦截器情况下执行结果，preHandle正序,postHandler和afterCompletion倒叙

1. MyIntercepor1.preHandle
2. MyIntercepor2.preHandle
3. 自定义方法
4. MyIntercepor2.postHandler
5. MyIntercepor1.postHandler
6. MyIntercepor2.afterCompletion
7. MyIntercepor1.afterCompletion


```xml
<!--spring-mvc.xml-->
<mvc:interceptors>
    <mvc:interceptor>
        <mvc:mapping path="/**/">
        <bean class="com.hodo.interceptor.MyIntercepor1" />
    </mvc:interceptor>
    <mvc:interceptor>
        <mvc:mapping path="/**/">
        <bean class="com.hodo.interceptor.MyIntercepor2" />
    </mvc:interceptor>
</mvc:interceptors>
```
## 异常处理
> 简单配置异常处理映射关系

```xml
<bean class="org.springframework.web.servlet.handler.SimpleMappingExceptionResolver">
    <property name"defaultErrorView" value="error"/>
    <property name="exceptionMappings">
        <map>
            <entry key="com.itheima.exception.MyException" value="error">
            <entry key="java.lang.ClassCastException" value="error"/>
        </map>
    </property>
</bean>
```
> 自定义异常处理器

```java
<!--com.hodo.resolver.MyExceptionResolver-->
public class MyExceptionResolver implements HandlerExceptionResolver{
    public ModelaAndView resolveException(HttpServletRequest httpServletRequest, HttpServletResponse httpServletResponse Object o,Exception e){
        if(e instanceof MyException){
            modelaAndView.addObject("info","自定义异常");
        }else if(e instanceof ClassCastException){
            modelaAndView.addObject("info","类型转换异常");
        }
        modelAndView.setViewName("error")
        return modelAndView;
    }
}
```
```java
<!--com.hodo.exception.MyException-->
public class MyException extends Exception{}
```
```xml
<!--spring-mvc.xml-->
<bean class="com.hodo.resolver.MyExceptionResolver"/>
```

## AOP
基于预编译器的动态代理

* Target：代理的目标对象。
* Proxy：结果代理类。
* Joinpoint：连接点，即方法。
* Pointcut：切入点，被增强的连接点。
* Advice：通知/增强，拦截后要运行的方法。
* Aspect：切面，切点和通知的结合。
* Weaving：织入，对象进行预编译为代理对象的动作

> 切点表达式

execution([修饰符] 返回值类型 包名.类名.方法名(参数))
* `execution(void com.hodo.aop.Target.*(..))`
* `execution(* void com.hodo.aop.*.*(..))`
* `execution(* void com.hodo.aop..*.*(..))`
* `execution(* *..*.*(..))`

> 通知类型


| 名称 | 标签 | 说明 |
| --- | --- | --- |
| 前置通知 | `<aop:before>` | 用于配置前置通知。指定增强的方法在切入点方法之前执行 |
| 后置通知 | `<aop:after-returning>` | 用于配置后置通知。指定增强的方法在切入点方法之后执行 |
| 环绕通知 | `<aop:around>` | 用于配置环绕通知。指定增强的方法在切入点方法之前和之后都执行 |
| 异常抛出通知 | `<aop:throwing>` | 用于配置异常抛出通知。指定增强的方法在出现异常时执行 |
| 最终通知 | `<aop:after>` | 用于配置最终通知。无论增强方式执行是否有异常都会执行 |


### 基于XML开发
```xml
<!--pom.xml-->
<dependency>
    <groupId>org.aspectj</groupId>
    <artifactId>aspectjweaver</artifactId>
    <version>1.8.4</version>
</dependency>
```
```java
<!--com.hodo.aop.TargetInterface-->
public interface TargetInterface{
    public void save;
}
```
```java
<!--com.hodo.aop.Target-->
public class Target implement TargetInterface{
    public void save(){
        System.out.println("save...")
    };
}
```
```java
<!--com.hodo.aop.MyAspect-->
public class MyAspect{
    public void before(){
        System.out.println("before...")
    };
    public Object around(ProceedingJoinPoint pjp) throws Throwable{
        System.out.println("环绕前通知~");
        Object proceed = pjp.proceed();
        System.out.println("环绕后通知~");
        return proceed;
    }
    public void after(){
        System.out.println("after...")
    };
}
```
```xml
<!--applicationContext.xml-->
<bean id="target" class="com.hodo.aop.Target"/>
<bean id="myAspect" class="com.hodo.aop.MyAspect" />

<aop:config>
    <aop:aspect ref="myAspect">
        <aop:pointcut id="myPointcut" expression="execution(* com.hodo.aop.*.*(..))" />
        <aop:before method="before" pointcut-ref="myPointcut"/>
        <aop:after method="after" pointcut-ref="myPointcut"/>
    </aop:aspect>
</aop:config>
```

### 基于注解开发

```java
<!--com.hodo.aop.Target-->
@component("target")
public class Target implement TargetInterface{
    public void save(){
        System.out.println("save...")
    };
}
```
```java
<!--com.hodo.aop.MyAspect-->
@component("myAspect")
@Aspect //标注切面
public class MyAspect{
    @Before("pointcut()"")
    public void before(){
        System.out.println("before...")
    };
    @Around("MyAspect.pointcut()")
    public Object around(ProceedingJoinPoint pjp) throws Throwable{
        System.out.println("环绕前通知~");
        Object proceed = pjp.proceed();
        System.out.println("环绕后通知~");
        return proceed;
    }
    @After("MyAspect.pointcut()")
    public void after(){
        System.out.println("after...")
    };
    @Pointcut(execution(* com.hodo.aop.*.*(..))
    public void pointcut(){}
}
```
```xml
<!--applicationContext.xml-->
<context:component-scan base-package="com.hd.aop"></context>
<aop:aspectj-autoproxy>
```

## 事务控制
### 平台事务管理器
* 获取事务的状态信息 Transactionstatus getTransaction (TransactionDefination defination)
* 提交事务 void commit (TransactionStatus status)
* 回滚事务 void rollback(TransactionStatus status)

### TransactionDefination
* 获得事务的隔离级别 int getIsolationLevel()
* 获得事务的传播行为 int getPropogationBehavior ()
* 获得超时时间 int getTimeout ()
* 是否只读 boolean isReadonly()

#### 事务隔离级别
* ISOLATYION_DEFAULT
* ISOLATION_READ_UNCOMMITTED
* ISOLATION_READ_COMMUTTED
* ISOLATION_REPEATABLE_READ
* ISOLATION_SERIALIZABEL

#### 事务传播行为
* REQUIRED:如果当前没有事务，就新建一个事务，如果已经存在一个事务中，加入到这个事务中。一般的选择(默认值)
* SUPPORTS:支持当前事务，如果当前没有事务，就以非事务方式执行(没有事务)
* MANDATORY:使用当前的事务，如果当前没有事务，就抛出异常
* REQUERS_NEW:新建事务，如果当前在事务中，把当前事务挂起
* NOTSUPPORTED:以非事务方式执行操作，如果当前存在事务，就把当前事务挂起
* NEVER:以非事务方式运行，如果当前存在事务，抛出异常
* NESTED:如果当前存在事务，则在嵌套事务内执行。如果当前没有事务，则执行REQUIRED类似的操作

#### 超时时间
默认值是-1，没有超时限制。如果有，以秒为单位进行设置
#### 是否只读
建议查询时设置为只读
  
### 事务运行状态
* 是否存储回滚点 boolean hasSavepoint ()
* 事务是否完成 boolean isCompleted()
* 是否是新事务 boolean isNewTransaction ()
* 事务是否回滚 boolean isRollbackonly()

### 基于XML的声明式事务控制
```xml
<!--applicationContext.xml-->
<bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionMlanager">
    <property name="dataSource" ref="dataSource" />
</bean>
<tx:advice id="txAdvice" transaction-manager="transactionManager">
    <tx:attributes>
         <tx:method name="find*" isolation="REPEATABLE" PROPAGATION="REQUIRED" timeout="-1" read-only="true">
        <tx:method name="*" isolation="REPEATABLE" PROPAGATION="REQUIRED" timeout="-1" read-only="false">
    </tx:attributes>
</tx:advice>
<aop:config>
    <aop:pointcut id="myPointcut" expression="execution(* com.hodo.aop.*.*(..))" />
    <aop:advisor advice-ref="txAdvice" pointcut="myPointcut">
    </aop:advisor>
</aop:config>
```

### 基于注解的声明式事务控制

```java
@Service("accountService")
@Transactional(isolation = Isolation.READ_COMMITTED)
public class AccountServiceImp implement AccountService{
    @Autowired
    private AccountDao accountDao;
    
    @Transactional(isolation = Isolation.READ_COMMITTED,propagation = Propagration.REQUIRED)
    public void transfer(String outMan, String inMan, double money){
        accountDao.out(outMan,money);
        accountDao.in(inMan,money)
    }
}
```
```xml
<!--applicationContext.xml-->
<tx:advice id="txAdvice" transaction-manager="transactionManager">
</tx:advice>

```

# Mybatis
> 默认事务不提交

1. 添加MyBatis坐标
2. 创建user数据表
3. 编写User实体类
4. 编写映射文件UserMapper.xml
5. 编写核心文件SqlMapCOnfig.xml
6. 测试

## 配置
```xml
<!--UserMapper.xml-->
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC"-//mybatis.org//DTD Mapper 3.0//EN""http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="userMapper">
    <delete id="delete" parameterType="java.lang.Integer">
        delete from user where id=#{id}
    </delete>
    <update id="update" parameterType="com.hd.domain.User">
        update user set username=#{username},password=#{password} where id = #{id}
    </update>
    <insert id="save" parameterType="user">
        insert into user values(#{id},#{username},=#{password})
    </insert>
    <select id="findAll" resultType="user">
        select * from User
    </select>
</mapper>
```
```xml
<!--sqlMapConfig.xml-->
<configuration>
    <properties resource="jdbc.properties" />
    <typeAliases>
        <!--手动注册-->
        <typeAlias type="com.hd.domain.User" alias="user"/>
        <typeAlias type="com.hd.domain.Order" alias="order"/>
        <typeAlias type="com.hd.domain.Role" alias="role"/>
         <!--自动注册-->
        <package name="com.hd.domain"></package>
    </typeAliases>
    <environments default="development">
        <environment id="developement">
            <transactionManager type="JDBC" />
            <dataSource type="P00LED">
                <property name="driver" value="${jdbc.driver}"/>
                <property name="url" value="${jdbc.url}"/>
                <property name="username" value="${jdbc.username}"/>
                <property name="password" value="${jdbc.password}"/>
            </dataSource>
        </environment>
    </environments>
    <!--加载映射文件-->
    <mappers>
        <mapper resource="com/itheima/mapper/UserMapper.xml"></mapper>
    </mappers>
</configuration>
```
> sqlSession

* <T> T selectOne (String statement, Object parameter)
* <E> List<E> selectList (String statement, Object parameter)
* int insert (String statement, Object parameter)
* int update (String statement, Object parameter)
* int delete (String statement, Object parameter)
* void commit();
* void rollback();

```java
//获得核心配置文件
InputStream resourceAsStream = Resources.getResourceAsStream("sqlMapConfig.xml");
//获得session工厂对象
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(resourceAsStream);
//获得session回话对象 openSession参数：true 是否自动提交
SqlSession sqlSession = sqlSessionFactory.openSession();
//执行操作 参数:namespacetid
sqlSession.insert("userMapper.save", user);
//mybatis执行更新操作 提交事务s
sqlSession.commit();
//释放资源
sqlSession.close():
```
### 注册sessionFactory
```xml
<!--sqlMapConfig.xml-->
<typeAliases>
    <!--自动注册-->
    <package name="com.hd.domain"></package>
</typeAliases>
```
```xml
<!--applicationContext.xml-->
<bean id="dataSource" class="com.mchange.v2.c3p0.comboPooledDataSource">
    <property name="driverClass" value="${jdbc.driver}"/>
    <property name="jdbcUrl" value="${jdbc.url}"/>
    <property name="user" value="${jdbc.username}"/>
    <property name="password" value="${jdbc.password}"/>
</bean>
<bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
    <property name="dataSource" ref="dataSource"/>
    <property name="configLocation" value="classpath:sqlMapConfig.xml"/>
</bean>
<bean class="org.mybatis.spring.mapper.MapperScannerConfigurer">
     <property name="basePackage" value="com.hd.mapper"/>
</bean>
```

## dao层动态实现

```java
<!--dao-->
public interface UserMapper{
    public List<User> findAll() throws IOException;
}
```
```java
<!--service-->
//获得核心配置文件
InputStream resourceAsStream = Resources.getResourceAsStream("sqlMapConfig.xml");
//获得session工厂对象
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(resourceAsStream);
//获得session回话对象 openSession参数：true 是否自动提交
SqlSession sqlSession = sqlSessionFactory.openSession();
UserMapper mapper = sqlSession.getMapper(UserMapper.class);
List<User> all = map.findAll();
```
```
<!--UserMapper.xml-->
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC"-//mybatis.org//DTD Mapper 3.0//EN""http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="userMapper">
    <select id="findAll" resultType="user">
        select * from User
    </select>
</mapper>
```
### 动态sql
> if

```xml
<select id="findByCondition" parameterType="user" resultType="user">
    select * from user
    <where>
        <if test="id!=0">and id=#{id}</if>
        <if test="username!=null">and username=#{username)</if>
        <if test="password!=null">and password=#(password)</if>
    </where>
</select>
```
> foreach

```xml
<select id="findByIds" parameterType="list" resultType="user">
    select * from user
    <where>
        <foreach collection="list" open="id in(" close=")" item="id" separator=",">
            #{id}
        </foreach>
    </where>
</select>
```

> include

```xml
<!--UserMapper-->
<sql id="selectUser">
    select * from  user
</sql>
<select id="findByIds" parameterType="list" resultType="user">
   <include refid="selectUser"></include>
    <where>
        <foreach collection="list" open="id in(" close=")" item="id" separator=",">
            #{id}
        </foreach>
    </where>
</select>
```
### 自定义类型转换器

```java
<!--com.hd.handler.DateTypeHandler-->
public class DateTypeHandler extends BaseTypeHandler<Date> {
    public void setNonNullParameter(PreparedStatement preparedStatement,int i,Date date,JdbcType jdbcType) thorws SQLException{}
        long time = data,getTime();
        preparedStatement.setLong(i,time);
    }
    public Date getNullableResult(ResultSet resultSet , String s) throws SQLException{
        long l = resultSet.getLong(s);
        Date date = new Date(l);
        return date;
    }
    public Date getNullableResult(ResultSet resultSet , int i) throws SQLException{
        long l = resultSet.getLong(i);
        Date date = new Date(l);
        return date;
    }
    public Date getNullableResult(CallableStatement callableStatement , int i) throws SQLException{
        long l = callableStatement.getLong(i);
        Date date = new Date(l);
        return date;
    }
}

```

```xml
<!--sqlMapConfig.xml-->
<typeHandler>
    <typeHandler hanlde="com.hd.handler.DateTypeHandler"></typeHandler>
</typeHandlers>
```

### plugins
```xml
<!--pom.xml-->
<dependency>
    <groupId>com.github.pagehelper</groupId>
    <artifactId>pagehelper</artifactId>
    <version>3.7.5</version>
</dependency>
<dependency>
    <groupId>com.github.jsqlparser</groupId>
    <artifactId>jsqlparser</artifactId>
    <version>0.9.1</version>
</dependency>
```

```xml
<!--sqlMapConfig.xml-->
<plugins>
    <plugin interceptor="com.github.pagehelper.PageHelper">
        <property name="dialect" value="mysql"></property>
    </plugin>
</plugins>
```

```java//获得核心配置文件
InputStream resourceAsStream = Resources.getResourceAsStream("sqlMapConfig.xml");
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(resourceAsStream);
SqlSession sqlSession = sqlSessionFactory.openSession();
UserMapper mapper = sqlSession.getMapper(UserMapper.class);

//设置页数pageNum和条数pageSize
pageHelper.startPage(2,3);

List<User> useList = map.findAll();

PageInfo<User> pageInfo = new PageInfo<User>(useList);
```
> pageInfo返回对象属性

| 属性 | 说明 |
| --- | --- |
| getPageNum | 当前页数 |
| getPageSize | 每页显示条数 |
| getTotal | 总条数 |
| getPages | 总页数 |
| getPrePage | 上一页 |
| getNextPage | 下一页 |
| isIsFirstPage | 是否是第一页 |
| isIsLastPage | 是否是最后一页 |

### 多表操作
#### 一对一
> 订单对应用户

```xml
<!--OrderMapper.xml-->
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC"-//mybatis.org//DTD Mapper 3.0//EN""http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<map
    <resultMap id="orderMap" type="order">
        <id column="oid" property="id"></id>
        <result column="orderTime" property="orderTime"></result>
        <result column="total" property="total"></result>
        <association property="user" javaType="user">
            <id colomn="uid" property="id"></id>
            <result column="username" property="username"></result>
            <result column="password" property="password"></result>
            <result column="birthday" property="birthday"></result>
        </association>
    </resultMap>
    <select id="findAll" resultMap="orderMap">
        select *,o.id oid from order o , user u where o.uid = u.id
    </select>
</mapper>
```
#### 一对多
> 用户对应订单

```xml
<!--UserMapper.xml-->
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC"-//mybatis.org//DTD Mapper 3.0//EN""http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<map
    <resultMap id="userMap" type="user">
        <id column="uid" property="id"></id>
        <result column="username" property="username"></result>
        <result column="password" property="password"></result>
        <result column="birthday" property="birthday"></result>
        <collection property="user" ofType="order">
            <id colomn="oid" property="id"></id>
            <result column="orderTime" property="orderTime"></result>
            <result column="total" property="total"></result>
        </association>
    </resultMap>
    <select id="findAll" resultMap="userMap">
        select *,o.id oid from order o , user u where o.uid = u.id
    </select>
</mapper>
```

#### 多对多
> 用户角色关系

```xml
<!--UserMapper.xml-->
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC"-//mybatis.org//DTD Mapper 3.0//EN""http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<map
    <resultMap id="userRoleMap" type="user">
        <id column="uid" property="id"></id>
        <result column="username" property="username"></result>
        <result column="password" property="password"></result>
        <result column="birthday" property="birthday"></result>
        <collection property="roleList" ofType="role">
            <id colomn="roleId" property="id"></id>
            <result column="roleName" property="roleName"></result>
            <result column="roleDesc" property="roleDesc"></result>
        </association>
    </resultMap>
    <select id="findAll" resultMap="userRoleMap">
        select *,o.id oid from order o , user u where o.uid = u.id
    </select>
</mapper>
```
### 注解开发

| 注解 | 说明 |
| --- | --- |
| @Insert | 新增 |
| @Update | 更新 |
| @Delete | 删除 |
| @Select | 查询 |
| @Result | 封装结果集 |
| @Results | 封装多个结果集 |
| @One | 封装一对一结果集 |
| @Many | 封装一对多结果集 |

> 加载映射关系

```xml
<!--sqlMapConfig.xml-->
<mappers>
    <package name="com.hd.mapper"></package>
</mappers>
```

#### 一对一
> 简单方式

```java
<!--com.hd.mapper.OrderMapper-->
public interface OrderMapper{
    @select("select *,o.id oid from order o , user u where o.uid = u.id")
    @Results({
        @Result(column = "oid",property = "id"),
        @Result(column = "orderTime",property = "orderTime"),
        @Result(column = "total",property = "total"),
        @Result(column = "uid",property = "userId"),
        @Result(column = "username",property = "user.username"),
        @Result(column = "password",property = "user.password"),
    })
    public List<Order> findAll();
}
```
> 常规方式

```java
<!--com.hd.mapper.UserMapper-->
public Interface UserMapper{
    @Select("select * from user where id=#{id}");
    public User findById(int id);
}
```
```java
<!--com.hd.mapper.OrderMapper-->
public interface OrderMapper{
    @select("select * from order")
    @Results({
        @Result(column = "id",property = "id"),
        @Result(column = "orderTime",property = "orderTime"),
        @Result(column = "total",property = "total"),
        @Result(column = "uid",
            property = "user",
            javaType = User.class
            one = @one(select = "com.hd.mapper.UserMapper.findById")
        ),
    })
    public List<Order> findAll();
}
```

#### 一对多
```java
<!--com.hd.mapper.OrderMapper-->
public interface OrderMapper{
    @Select("select * from orders where uid=#{uid}")
    public List<Order> findByUid(int uid);
}
```
```java
<!--com.hd.mapper.UserMapper-->
public interface UserMapper{
    
    @select("select * from user")
    @Results({
        @Result(id = true, column = "id", property = "id"),
        @Result(column = "username",property = "username"),
        @Result(column = "password",property = "password"),
        @Result(
            column = "id",
            property = "orderList",
            javaType = list.class,
            many = @Many(select = "com.hd.mapper.OrderMapper.findByUid")
        ),
    })
    public List<User> findUserAndOrderAll();
}
```
#### 多对多

```java
<!--com.hd.mapper.RoleMapper-->
public interface RoleMapper{
    @select("select * from sys_user_role ur , sys_role r where ur.roleId = r.id and ur.userId = #{uid}")
    public List<Role> findByUid(int uid);
}
```
```java
<!--com.hd.mapper.UserMapper-->
public interface UserMapper{
    
    @select("select * from user")
    @Results({
        @Result(id = true, column = "id", property = "id"),
        @Result(column = "username",property = "username"),
        @Result(column = "password",property = "password"),
        @Result(
            column = "id",
            property = "roleList",
            javaType = list.class,
            many = @Many(select = "com.hd.mapper.RoleMapper.findByUid")
        ),
    })
    publick List<User> findUserAndRoleAll();
}
```