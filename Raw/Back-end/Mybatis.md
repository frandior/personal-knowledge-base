[TOC]

# Mybatis

## 快速入门

1.  导坐标

```xml
<!--pom.xml-->
<dependency>
    <groupId>org.mybatis</groupId>
    <artifactId>mybatis</artifactId>
    <version>3.5.5</version>
</dependency>
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>5.1.46</version>
</dependency>
```

1.  配置文件

*   开启下划线转驼峰
*   指定包名名，resultType省略全包名，`resultType="类名"`
*   指定包扫描加载mapper文件

```xml
<!--src/main/resources/mybatis-config.xml-->
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
        PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <settings>
        <!--开启下划线转驼峰-->
        <setting name="mapUnderscoreToCamelCase" value="true"/>
    </settings>
        <!--添加类别名-->
    <typeAliases>
        <package name="com.hodo.pojo"/>
    </typeAliases>
    <environments default="development">
        <environment id="development">
            <transactionManager type="JDBC"/>
            <dataSource type="POOLED">
                <property name="driver" value="com.mysql.jdbc.Driver"/>
                <property name="url" value="jdbc:mysql://47.122.79.211:3306/Test?useSSL=false"/>
                <property name="username" value="gememememe"/>
                <property name="password" value="QAZwsx741"/>
            </dataSource>
        </environment>
    </environments>
    <mappers>
        <!--扫描指定包-->
        <package name="com.hodo.mapper" />
    </mappers>
</configuration>
```

1.  database新增数据库链接
2.  安装 MybatisX 插件

## Mapper代理

> 要求声明文件和sql文件target中在同一文件夹中，即全包名相同

    项目结构/
    ├── src/
    │   ├── main/
    │   │   ├── java/
    │   │   │   └── com/
    │   │   │       └── hodo/
    │   │   │           └── mapper/
    |   |   |               └── UserMapper.interface
    │   │   └── resources/
    │   │       └── com/
    │   │   │   |   └── hodo/
    │   │   │   |       └── mapper/
    |   |   |   |           └── UserMapper.xml
    │   │       └── mybatis-config.xml
    │   └── test/
    │       └── java/
    ├── pom.xml
    ├── README.md
    └── .gitignore

## 映射关系

> 当resultType与数据库表名不一致时使用

```xml
<resultMap id="brandResultMap" type="brand">
    <result column="brand_name" property="brandName"/>
    <result column="company_name" property="companyName"/>
</resultMap>

<select id="getBrandList" resultMap="brandResultMap">
    select * from tb_brand;
</select>
```

## SQL设置参数方式

1.  散装参数

```java
<!--com.hodo.mapper.BrandMapper.interface-->

List<Brand> getBrandListByCondition(@Param("status") int status, @Param("companyName") String companyName, @Param("brandName") String brandName);
```

```java
<!--com.hodo.test.testBrand.java-->

Integer status = 1;
String companyName = "华为";
String brandName = "华为";

List<Brand> brandList = brandMapper.getBrandListByCondition(status, companyName, brandName);
```

1.  实体类封装

```java
<!--com.hodo.mapper.BrandMapper.interface-->

List<Brand> getBrandListByCondition(Brand brand);
```

```java
<!--com.hodo.test.testBrand.java-->

Brand brand = new Brand();
brand.setStatus(1);
brand.setCompanyName("华为");
brand.setBrandName("华为");

List<Brand> brandList = brandMapper.getBrandListByCondition(brand);
```

1.  map集合

```java
<!--com.hodo.mapper.BrandMapper.interface-->

List<Brand> getBrandListByCondition(Map map);
```

```java
<!--com.hodo.test.testBrand.java-->

Map map = new HashMap();
map.put("status",1);
map.put("companyName","华为");
map.put("brandName","华为");

List<Brand> brandList = brandMapper.getBrandListByCondition(map);
```

## 动态SQL

*   if判断标签，属性test内输入条件
*   where功能标签，自动处理连接符
*   choose匹配标签，类似switch case default
*   set标签，自动处理连接符
*   foreach标签，数组拼接成字符串
    *   collection 默认填array，除非接口@Param("自定义名称")才可以使用自定义名称`void deleteBrandByIds(@Param("ids") int[] ids);`

```xml
<mapper namespace="com.hodo.mapper.BrandMapper">
    <select id="getBrandListByCondition" resultType="Brand">
        select * from tb_brand
        <where>
            <if test="status != null">
                status = #{status}
            </if>
            <if test="companyName != null and companyName != ''">
             and  company_name like "%${companyName}%"
            </if>
            <if test="brandName != null and brandName != ''">
             and  brand_name like "%${brandName}%"
            </if>
        </where>
    </select>
    <select id="getBrandListByConditionSingle" resultType="com.hodo.pojo.Brand">
        select * from tb_brand
        <where>
            <choose>
                <when test="status != null">
                    status = #{status}
                </when>
                <when test="companyName != null and companyName != ''">
                    company_name like "%${companyName}%"
                </when>
                <when test="brandName != null and brandName != ''">
                    brand_name like "%${brandName}%"
                </when>
                <!--防止不传参数报错-->
                <otherwise>
                    1 = 1
                </otherwise>
            </choose>
        </where>
    </select>
    <update id="uppdateBrand">
        update tb_brand
        <set>
            <if test="brandName != null and brandName != ''">
                brand_name = #{brandName}
            </if>
            <if test="companyName != null and companyName != ''">
                company_name = #{companyName}
            </if>
            <if test="ordered != null">
                ordered = #{ordered}
            </if>
            <if test="description != null and description != ''">
                description = #{description}
            </if>
            <if test="status != null">
                status = #{status}
            </if>
        </set>
        where id = #{id};
    </update>
    <delete id="deleteBrandByIds">
        delete from tb_brand where id in
        <foreach item="id" collection="array" open="(" separator="," close=")">
            #{id}
        </foreach>
    </delete>
</mapper>
```

## 事务

> 默认是关闭自动提交

```java
<!--com.hodo.test.testBrand.java-->
String resource = "mybatis-config.xml";
InputStream inputStream = Resources.getResourceAsStream(resource);
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
<!--开启自动提交-->
SqlSession sqlSession = sqlSessionFactory.openSession(true);

<!--手动提交-->
sqlSession.commit();
sqlSession.close();
```

## 主键返回

*   useGeneratedKeys 用于获取数据库自动生成的主键值
*   keyProperty 对应数据库主键

```xml
<mapper namespace="com.hodo.mapper.BrandMapper">
    <insert id="createBrand" useGeneratedKeys="true" keyProperty="id">
        insert into tb_brand(brand_name,company_name,ordered,description,status) values(#{brandName},#{companyName},#{ordered},#{description},#{status});
    </insert>
</mapper>
```

```java
<!--com.hodo.test.testBrand.java-->
brandMapper.createBrand(brand);
Integer i = brand.getId();
System.out.println("createBrand: "+i);
```

## 注解开发

> 适用于简单操作

*   @Select
*   @Update
*   @Insert
*   @Delete

# MyBatisPlus

## 快速入门

1.  配置坐标

```xml
<!--pom.xml-->
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>druid</artifactId>
    <version>1.2.6</version>
</dependency>
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-boot-starter</artifactId>
    <version>3.4.3.4</version>
</dependency>
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

1.  database连接数据库
2.  生成domain下的类文件,指定表名`@TableName`

```java
<!--com.hodo.domain.User-->
@TableName("tb_user")
public class User{
    //...
}
```

1.  创建Dao，需要继承BaseMapper，并且配置注解@Mapper不然扫描不到

```java
<!--com.hodo.dao.UserDao-->
@Mapper
public interface UserDao extends BaseMapper<User> {
}
```

1.  测试

```java
@SpringBootTest
class MpApplicationTests {
    @Autowired
    UserDao userDao;
    @Test
    void testGetAll() {
        List<User> users = userDao.selectList(null);
        System.out.println(users);
    }
}
```

## 标准数据CRUD

| 功能     | MP接口                                                     |
| ------ | -------------------------------------------------------- |
| 新增     | int insert(T t)                                          |
| 删除     | int deleteById(Serializable id)                          |
| 修改     | int updateById(T t)                                      |
| 根据id查询 | T selectById(Serializable id)                            |
| 查询全部   | List&lt;T&gt; selectList()                               |
| 分页查询   | IPage&lt;T&gt; selectPage(IPage&lt;T&gt; page)           |
| 按条件查询  | Ipage&lt;T&gt; selectPage(Wrapper&lt;T&gt; queryWrapper) |

### lombok

@Data包含如下：
@Getter                // 为所有字段生成 getter 方法
@Setter                // 为所有非 final 字段生成 setter 方法
@ToString              // 生成 toString() 方法
@EqualsAndHashCode     // 生成 equals() 和 hashCode() 方法
@RequiredArgsConstructor  // 生成包含 final 字段的构造方法

### 分页

*   新增分页拦截器

```java
<!--com.hodo.config.MpConfig-->
@Configuration
public class MpConfig {
    @Bean
    public MybatisPlusInterceptor mpInterceptor(){
        MybatisPlusInterceptor mpInterceptor = new MybatisPlusInterceptor();
        mpInterceptor.addInnerInterceptor(new PaginationInnerInterceptor());
        return mpInterceptor;
    }
}
```

*   调用

```java
@Test
public void testGetByPage(){
    IPage page = new Page(1,3);
    userDao.selectPage(page,null);
    System.out.println(page.getRecords());
}
```

### 条件查询

*   方式一

```java
@Test
public void testGetByPage(){
    QueryWrapper queryWrapper = new QueryWrapper();
    queryWrapper.like("Phone","%000%");
    IPage page = new Page(1,3);
    userDao.selectPage(page,queryWrapper);
    for (Object record : page.getRecords()) {
        System.out.println(record);
    }
}
```

*   方式二

```java
@Test
public void testGetByPage(){
    QueryWrapper<User> queryWrapper = new QueryWrapper<>();
    queryWrapper.lambda().like(User::getPhone,"%000%");
    IPage page = new Page(1,3);
    userDao.selectPage(page,queryWrapper);
    for (Object record : page.getRecords()) {
        System.out.println(record);
    }
}
```

*   方式三(推荐)

```java
@Test
public void testGetByPage(){
    LambdaQueryWrapper<User> lambdaQueryWrapper = new LambdaQueryWrapper<>();
    lambdaQueryWrapper.like(User::getPhone,"%000%");
    IPage page = new Page(1,3);
    userDao.selectPage(page,lambdaQueryWrapper);
    for (Object record : page.getRecords()) {
        System.out.println(record);
    }
}
```

### QueryWrapper方法

#### 📊 基本比较方法

| 方法             | 示例                         | SQL 对应                     | 说明      |
| -------------- | -------------------------- | -------------------------- | ------- |
| **eq**         | `eq("name", "张三")`         | `name = '张三'`              | 等于      |
| **ne**         | `ne("status", 0)`          | `status != 0`              | 不等于     |
| **gt**         | `gt("age", 18)`            | `age > 18`                 | 大于      |
| **ge**         | `ge("score", 60)`          | `score >= 60`              | 大于等于    |
| **lt**         | `lt("price", 100)`         | `price < 100`              | 小于      |
| **le**         | `le("count", 10)`          | `count <= 10`              | 小于等于    |
| **between**    | `between("age", 18, 30)`   | `age BETWEEN 18 AND 30`    | 在...之间  |
| **notBetween** | `notBetween("id", 1, 100)` | `id NOT BETWEEN 1 AND 100` | 不在...之间 |

#### 📈 复杂比较方法

| 方法            | 示例                               | SQL 对应                   | 说明     |
| ------------- | -------------------------------- | ------------------------ | ------ |
| **like**      | `like("name", "张%")`             | `name LIKE '张%'`         | 模糊查询   |
| **notLike**   | `notLike("name", "admin%")`      | `name NOT LIKE 'admin%'` | 模糊查询否定 |
| **likeLeft**  | `likeLeft("name", "%张")`         | `name LIKE '%张'`         | 左模糊    |
| **likeRight** | `likeRight("name", "张%")`        | `name LIKE '张%'`         | 右模糊    |
| **isNull**    | `isNull("description")`          | `description IS NULL`    | 为空     |
| **isNotNull** | `isNotNull("email")`             | `email IS NOT NULL`      | 非空     |
| **in**        | `in("id", Arrays.asList(1,2,3))` | `id IN (1,2,3)`          | 在...中  |
| **notIn**     | `notIn("status", 0,1)`           | `status NOT IN (0,1)`    | 不在...中 |

#### 🔄 逻辑运算方法

| 方法         | 示例                                                           | SQL 对应                                         | 说明       |
| ---------- | ------------------------------------------------------------ | ---------------------------------------------- | -------- |
| **and**    | `and(w -> w.eq("a",1).eq("b",2))`                            | `a = 1 AND b = 2`                              | 与连接      |
| **or**     | `or(w -> w.eq("a",1).eq("b",2))`                             | `a = 1 OR b = 2`                               | 或连接      |
| **nested** | `nested(w -> w.eq("a",1).or().eq("b",2))`                    | `(a = 1 OR b = 2)`                             | 嵌套条件     |
| **apply**  | `apply("date_format(create_time,'%Y-%m') = {0}", "2023-10")` | `date_format(create_time,'%Y-%m') = '2023-10'` | SQL 语句片段 |

## 📁 字段相关方法

| 方法            | 示例                                                    | SQL 对应                 | 说明             |
| ------------- | ----------------------------------------------------- | ---------------------- | -------------- |
| **select**    | `select("id", "name", "age")`                         | `SELECT id, name, age` | 指定查询字段         |
| **entity**    | `entity(new User().setStatus(1))`                     | 实体条件                   | 通过实体设置条件       |
| **setEntity** | `setEntity(user)`                                     | 实体条件                   | 设置实体条件         |
| **from**      | `from("user u")`                                      | `FROM user u`          | 指定表（可带别名）      |
| **last**      | `last("limit 10")`                                    | `LIMIT 10`             | 拼接在 SQL 最后     |
| **exists**    | `exists("SELECT 1 FROM role r WHERE r.user_id = id")` | `EXISTS(...)`          | EXISTS 子查询     |
| **notExists** | `notExists("SELECT ...")`                             | `NOT EXISTS(...)`      | NOT EXISTS 子查询 |

#### 🎯 排序和分组方法

| 方法              | 示例                                    | SQL 对应                           | 说明       |
| --------------- | ------------------------------------- | -------------------------------- | -------- |
| **orderByAsc**  | `orderByAsc("age")`                   | `ORDER BY age ASC`               | 升序排序     |
| **orderByDesc** | `orderByDesc("create_time")`          | `ORDER BY create_time DESC`      | 降序排序     |
| **orderBy**     | `orderBy(true, true, "age", "score")` | `ORDER BY age ASC, score ASC`    | 可控制方向的排序 |
| **groupBy**     | `groupBy("department_id", "gender")`  | `GROUP BY department_id, gender` | 分组       |
| **having**      | `having("count(*) > {0}", 10)`        | `HAVING count(*) > 10`           | 分组条件     |

#### 空值判定

> lambdaQueryWrapper方法下的第一个参数condition，boolean表示是否启用

1.  创建查询对象

```java
<!--com.hodo.domain.query.UserQuery-->
@Data
public class UserQuery extends User {
    private Integer ageLimit;
}
```

1.  测试

```java
@Test
public void testGetByPage(){
    UserQuery userQuery = new UserQuery();
    userQuery.setAge(23);
    LambdaQueryWrapper<User> lambdaQueryWrapper = new LambdaQueryWrapper<>();
    lambdaQueryWrapper.lt(null != userQuery.getAgeLimit(),User::getAge,userQuery.getAgeLimit()).gt(null != userQuery.getAge(),User::getAge,userQuery.getAge());
    IPage page = new Page(1,3);
    userDao.selectPage(page,lambdaQueryWrapper);
    for (Object record : page.getRecords()) {
        System.out.println(record);
    }
}
```

#### 查询投影

*   LambdaQueryWrapper：`lambdaQueryWrapper.select(User::getId, User::getName);`
*   QueryWrapper：`queryWrapper.select("id","name")`
*   count(\*)：

```java
@Test
public void testGetCount(){
    QueryWrapper<User> userQueryWrapper = new QueryWrapper<>();
    userQueryWrapper.select("profession, count(*) as sum").groupBy("profession");
    List<Map<String, Object>> users = userDao.selectMaps(userQueryWrapper);
    System.out.println("users = " + users);
}
```

#### 表映射关系

*   `@TableName("表名称")`：数据库中对应的表名
*   `@TableField("字段名")`：数据库中对应的字段名
*   `@TableField(exist = false)`：该字段在表中不存在即自定义字段
*   `@TableField(select = false)`：不参与查询即不展示

#### id生成策略

> `@TableId`

IdType枚举值：

*   AUTO：数据库自增
*   INPUT: 必填
*   ASSIGN\_IN：雪花算法（long）
*   ASSIGN\_UUID：uuid

<!---->

    public class User{
        @TableId(type = IdType.AUTO)
        private Long id;
    }

#### application.yaml配置项

```yaml
mybatis-plus:
  # 全局配置
  global-config:
    db-config:
      # 1. 表名前缀配置
      table-prefix: tb_  # 自动去除表名的 tb_ 前缀
      # 2. 表名下划线转驼峰（默认true，可选）
      table-underline: true
      # 3. 字段名下划线转驼峰（默认true，可选）
      column-underline: true
      # 4. 主键类型
      id-type: auto
      # 5. 逻辑删除字段名（如果有）
      logic-delete-field: deleted
      # 6. 逻辑删除值
      logic-delete-value: 1
      logic-not-delete-value: 0
  # MyBatis 配置
  configuration:
    # 开启驼峰命名映射
    map-underscore-to-camel-case: true
    # 打印 SQL（调试用）
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
  # 别名包扫描
  type-aliases-package: com.example.entity
  # XML 位置
  mapper-locations: classpath:mapper/*.xml
```

### 逻辑删除

> 原理：mybatis-plus会把delete改成update，select查询也会自动带上条件 deleted = 0

1.  数据库新增deleted，删除标志：0-未删除，1-已删除，默认0
2.  `@TableLogic(value = "0",deval = "1")`指定类中的逻辑删除字段
3.  建议使用全局配置

```xml
mybatis-plus:
  # 全局配置
  global-config:
    db-config:
        # 逻辑删除字段名（如果有）
        logic-delete-field: deleted
        # 逻辑删除值
        logic-delete-value: 1
        logic-not-delete-value: 0
```

### 线程安全
1. 悲观锁：添加同步锁，确保线程串行执行；
2. 乐观锁：在数据更新时判断是否有其他线程对数据做了修改；
	* 没有修改则自己进行修改；
	* 有则重试或抛异常；

> 原理：更新操作时需要带上version，MP会自动+1放在set中

1.  数据库新增version，版本号，默认1
2.  新增MP拦截器`new OptimisticLockerInnerInterceptor()`
3.  `@Version`指定类中的版本号字段
4.  更新时先获取数据库中的对象再赋值，然后提交更新

> CAS法：不在维护version字段，扣减的字段用于查询
```sql
set stock = stock - 1 where id = 10 and stock > 0;
```