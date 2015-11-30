<!-- MarkdownTOC -->

- [什么是 mybatis ？](#什么是-mybatis-？)
- [几个核心对象的作用域和生命周期](#几个核心对象的作用域和生命周期)
  - [1. SqlSessionFactoryBuilder](#1-sqlsessionfactorybuilder)
  - [2. SqlSessionFactory](#2-sqlsessionfactory)
  - [3. SqlSession](#3-sqlsession)
  - [4. Mapper Instances](#4-mapper-instances)
- [配置文件](#配置文件)
  - [1. properties](#1-properties)
  - [2. settings](#2-settings)
  - [3. typeAlias](#3-typealias)
  - [4. typeHandler](#4-typehandler)
- [~~待添加~~](#~~待添加~~)
  - [5. 处理 enum](#5-处理-enum)
- [~~待添加~~](#~~待添加~~-1)
  - [6. objectFactory](#6-objectfactory)
- [~~待添加~~](#~~待添加~~-2)
  - [7. plugins](#7-plugins)
- [~~待添加~~](#~~待添加~~-3)
  - [8. environments](#8-environments)
- [Dynamic SQL](#dynamic-sql)
  - [1. if](#1-if)
- [```](#)
  - [2. choose (when, otherwise)](#2-choose-when-otherwise)
  - [3. trim (where, set)](#3-trim-where-set)
  - [4. foreach](#4-foreach)
  - [5. bind](#5-bind)
  - [6. mylti-db vendor support](#6-mylti-db-vendor-support)
  - [7. pluggable scripting languages for dynamic SQL](#7-pluggable-scripting-languages-for-dynamic-sql)
- [多对多映射](#多对多映射)
- [延迟加载](#延迟加载)
- [一级缓存和二级缓存](#一级缓存和二级缓存)
  - [1. 一级缓存](#1-一级缓存)
  - [2. 二级缓存](#2-二级缓存)
- [logging](#logging)
  - [1. mybatis 的日志工厂会按照以下顺序搜寻并使用该日志](#1-mybatis-的日志工厂会按照以下顺序搜寻并使用该日志)
  - [2. 有些软件内嵌了日志。](#2-有些软件内嵌了日志。)
- [获取主键](#获取主键)
- [与 spring 整合](#与-spring-整合)
  - [1. 整合后，由 spring 来管理 sqlSessionFactory ，applicationContext.xml ：](#1-整合后，由-spring-来管理-sqlsessionfactory-，applicationcontextxml-：)
  - [2. 整合后，原始 dao 开发方法](#2-整合后，原始-dao-开发方法)
  - [3. 整合后， mapper 代理类开发方式](#3-整合后，-mapper-代理类开发方式)
- [mybatis 逆向工程](#mybatis-逆向工程)
  - [使用步骤](#使用步骤)

<!-- /MarkdownTOC -->


---
## <a name="whatismybatis">什么是 mybatis ？</a>
- mybatis 是持久层框架，它支持定制 sql ， 存储过程和高级映射。它可以使用 **xml 文件**或者**注解**来配置和映射**基本数据类型**，**Map 接口**和 **POJO 对象**。

---
## <a name="importantOBJ">几个核心对象的作用域和生命周期</a>
### <a name="SqlSessionFactoryBuilder">1. SqlSessionFactoryBuilder</a>
- 它的使命就是仅仅创建 SqlSessionFactory ， 之后可以马上扔掉。  
- 因此，SqlSessionFactoryBuilder 的实例的作用域最好是 **Method Scope** (i.e. 方法的局部变量)。

### <a name="SqlSessionFactory">2. SqlSessionFactory</a>
- SqlSessionFactory 一旦被创建了，就应该存在于应用执行的整个周期。  
- 所以，它的作用域最好是 **Application Scope**。  
- 比如，可以通过**单实例模式**来实现。 
- Mubatis 有一个工具类 **Resource** ，它用来加载资源，创建 SqlSessionFactory 的示例如下：

```java
String resource = "yourpath/mybatis-config.xml";
InputStream inputStream = Resource.getResourceAsStream(resource);
SqlSessionFactory session = new         SqlSessionFactoryBuilder().build(inputStream);
```

### <a name="SqlSession">3. SqlSession</a>
- SqlSession 是线程不安全的，每一个线程应该拥有自己的一个 SqlSession 实例。
- 因此， SqlSession 的作用域最好是 **Request Scope** ，或者 ** Method Scope** 。  
- 永远不要把 SqlSession 的实例作为静态字段或者类的实例变量。
- 一定记得关闭 session 。
- 下面是它的示意用法：

```java
SqlSession session = sqlSessionFactory.openSession(); 
try { 
  // do work 
} finally { 
  session.close(); 
}
```

### <a name="MapperIns">4. Mapper Instances</a>
* Mapper 是用来绑定 Statement 的接口。  
* Mapper 的实例是通过 SqlSession 获取的。  
* 从技术上来说，Mapper 和 SqlSession 可以是一样的作用域，但是在 Request Scope 管理太多的资源是不合适的。  
* 因此， Mapper 的作用域最好是 **Method Scope** 。  
* 另外，跟 SqlSession 不同，Mapper 不需要显式关闭。  
* 下面是它的示意用法：

```java
SqlSession session = sqlSessionFactory.openSession(); 
try { 
  BlogMapper mapper = session.getMapper(BlogMapper.class); 
  // do work 
} finally { 
  session.close(); 
} 
```

---
## <a name="config">配置文件</a>
**<a name="globalConfig">全局配置文件结构</a>**  
![全局配置文件结构](https://raw.githubusercontent.com/CSY111/note/master/images/mybatis/globalConfig.PNG)
### <a name="properties">1. properties</a>

```xml
<properties resource="org/mybatis/example/config.properties"> 
  <property name="username" value="dev_user"/> 
  <property name="password" value="F2Fa3!33TYyg"/> 
</properties>
```
* 1.1 从外部导入配置文件的话，这样配置：
```xml
<properties resource="db.properties"> 
</properties>
```

* 1.2 properties 配置的属性能被其他地方动态引用，例如
```xml
<dataSource type="POOLED"> 
      <property name="driver" value="${driver}"/> 
      <property name="url" value="${url}"/> 
      <property name="username" value="${username}"/> 
      <property name="password" value="${password}"/> 
</dataSource> 
```

* 1.3 mybatis 加载属性的顺序：
  * 在 properties 便签中所包含的 property 属性
  * 从 classpath resource 处或者从 url 属性处读取的属性
  * 传递给方法参数的属性

  **因此**，方法参数中的属性优先级最高。

### <a name="settings">2. settings</a>
```xml
<settings> 
  <setting name="cacheEnabled" value="true"/> 
  <setting name="lazyLoadingEnabled" value="true"/> 
  <setting name="multipleResultSetsEnabled" value="true"/> 
  <setting name="useColumnLabel" value="true"/> 
  <setting name="useGeneratedKeys" value="false"/> 
  <setting name="autoMappingBehavior" value="PARTIAL"/> 
  <setting name="defaultExecutorType" value="SIMPLE"/> 
  <setting name="defaultStatementTimeout" value="25"/> 
  <setting name="safeRowBoundsEnabled" value="false"/> 
  <setting name="mapUnderscoreToCamelCase" value="false"/> 
  <setting name="localCacheScope" value="SESSION"/> 
  <setting name="jdbcTypeForNull" value="OTHER"/> 
  <setting name="lazyLoadTriggerMethods" value="equals,clone,hashCode,toString"/> 
</settings> 
```

### <a name="typeAlias">3. typeAlias</a>
* 一条一条地配

```xml
<typeAliases> 
    <typeAlias alias="Author" type="domain.blog.Author"/> 
    <typeAlias alias="Blog" type="domain.blog.Blog"/> 
    <typeAlias alias="Comment" type="domain.blog.Comment"/> 
</typeAliases> 
```

* 批量配别名
```xml
<typeAliases> 
    <package name="com.csy.mybatis.po" />
</typeAliases> 
```
  - 这样，该包下只需写 user (或者 User) 就可以指代 com.csy.mybatis.po.User .
  - 若该 bean 有注解，例如：
```java
@Alias("user2")
public class User {
  ...
}
```
则，user2 会被使用。

### <a name="typeHandler">4. typeHandler</a>
~~待添加~~
---

### <a name="enum">5. 处理 enum</a>
~~待添加~~
---

### <a name="objectFactory">6. objectFactory</a>
~~待添加~~
---

### <a name="plugins">7. plugins</a>
~~待添加~~
---

### <a name="environments">8. environments</a>
* 可以配置多个 environments ，但是一个 enviromnents 只能同时给一个 SqlSessionFactory 实例。
* 一个数据库一个 SqlSessionFactory 实例。

```xml
<environments default="development"> 
    <environment id="development"> 
      <transactionManager type="JDBC"> 
        <property name="..." value="..."/> 
      </transactionManager> 
      <dataSource type="POOLED"> 
         <property name="driver" value="${driver}"/> 
         <property name="url" value="${url}"/> 
         <property name="username" value="${username}"/> 
         <property name="password" value="${password}"/> 
      </dataSource> 
    </environment> 
</environments> 
```

---
## <a name="dynamicSql">Dynamic SQL</a>
```
•  if 
•  choose (when, otherwise) 
•  trim (where, set) 
•  foreach
```
### <a name="if">1. if</a>

```xml
<select id="findActiveBlogLike"  resultType="Blog"> 
  SELECT * FROM BLOG WHERE state = ‘ACTIVE’ 
  <if test="title != null"> 
    AND title like #{title} 
  </if> 
  <if test="author != null and author.name != null"> 
    AND author_name like #{author.name} 
  </if> 
</select>
```
---
### <a name="choose">2. choose (when, otherwise)</a>
```xml
<select id="findActiveBlogLike" resultType="Blog"> 
  SELECT * FROM BLOG WHERE state = ‘ACTIVE’ 
  <choose> 
    <when test="title != null"> 
       AND title like #{title} 
    </when> 
    <when test="author != null and author.name != null"> 
       AND author_name like #{author.name} 
    </when> 
    <otherwise> 
       AND featured = 1 
    </otherwise> 
  </choose> 
</select> 
```

### <a name="trim">3. trim (where, set)</a>
- set

```xml
<update id="updateAuthorIfNecessary"> 
  update Author 
    <set> 
       <if test="username != null">username=#{username},</if> 
       <if test="password != null">password=#{password},</if> 
       <if test="email != null">email=#{email},</if> 
       <if test="bio != null">bio=#{bio}</if> 
    </set> 
  where id=#{id} 
</update> 
```
- trim 最灵活，where 和 set 也可以用 trim 来实现

```xml
<insert id="insertSelective" parameterType="com.csy.ssm.po.Order">
	<selectKey resultType="java.lang.Integer" keyProperty="orderId"
		order="AFTER">
		SELECT LAST_INSERT_ID()
	</selectKey>
	insert into bs_order
	<trim prefix="(" suffix=")" suffixOverrides=",">
		<if test="orderStatus != null">
			order_status,
		</if>
		<if test="orderNum != null">
			order_num,
		</if>
		<if test="userIdFK != null">
			user_id_fk,
		</if>
	</trim>
	<trim prefix="values (" suffix=")" suffixOverrides=",">
		<if test="orderStatus != null">
			#{orderStatus,jdbcType=INTEGER},
		</if>
		<if test="orderNum != null">
			#{orderNum,jdbcType=VARCHAR},
		</if>
		<if test="userIdFK != null">
			#{userIdFK,jdbcType=INTEGER},
		</if>
	</trim>
</insert>
```

### <a name="foreach">4. foreach</a>
```xml
<select id="selectPostIn" resultType="domain.blog.Post"> 
  SELECT * 
  FROM POST P 
  WHERE ID in 
  <foreach item="item" index="index" collection="list" 
        open="(" separator="," close=")"> 
           #{item} 
  </foreach> 
</select> 
```

### <a name="bind">5. bind</a>
```xml
<select id="selectBlogsLike" resultType="Blog"> 
  <bind name="pattern" value="'%' + _parameter.getTitle() + '%'" /> 
  SELECT * FROM BLOG 
  WHERE title LIKE #{pattern} 
</select> 
```

### <a name="multi-db">6. mylti-db vendor support</a>
```xml
   <insert id="insert"> 
     <selectKey keyProperty="id" resultType="int" order="BEFORE"> 
        <if test="_databaseId == 'oracle'"> 
           select seq_users.nextval from dual 
        </if> 
        <if test="_databaseId == 'db2'"> 
           select nextval for seq_users from sysibm.sysdummy1" 
        </if> 
     </selectKey> 
     insert into users values (#{id}, #{name}) 
  </insert>    
```

### <a name="pluggable_script">7. pluggable scripting languages for dynamic SQL</a>
- 7.1 可以通过实现下面的接口来插入一个脚本语言

```java
public interface LanguageDriver {
    // ...
}
```
- 7.2 当定制好了一个 **language driver** 后，可以把它设为默认值：在  **mybatis-config.xml** 中，

```xml
  <typeAliases> 
     <typeAlias type="org.sample.MyLanguageDriver" alias="myLanguage"/> 
  </typeAliases> 
  <settings> 
     <setting name="defaultScriptingLanguage" value="myLanguage"/> 
  </settings>
```
- 7.3 也可以不设为默认值，而在特定的 statement 中使用：

```xml
  <select id="selectBlog" lang="myLanguage"> 
     SELECT * FROM BLOG 
  </select> 
```
- 7.4 如果使用注解的话，这样设置：

```java
  public interface Mapper { 
     @Lang(MyLanguageDriver.class) 
     @Select("SELECT * FROM BLOG") 
     List<Blog> selectBlog(); 
   }
```



---
## 多对多映射


---
## 延迟加载
需求：查询订单和该订单的用户，要求用户在需要时才加载。
* mybatis-config.xml:

```xml
<settings>
	<setting name="lazyLoadingEnabled" value="true"/>
	<setting name="aggressiveLazyLoading" value="false"/>
</settings
```

* OrderMapper.xml:

```xml
<mapper namespace="com.csy.mybatis.mapper.OrderMapper">
    <resultMap type="com.csy.mybatis.po.Order" id="findOrderUserLazyLoadResultMap">
        <id column="order_id" property="orderId" />
        <result column="order_status" property="orderStatus" />
        <result column="order_num" property="orderNum" />
        <result column="order_time" property="orderTime" />
        <result column="order_amount" property="orderAmount" />
        <result column="user_id_fk" property="userIdFK" />
        
        <!-- 配置延迟加载 -->
        <association property="user" javaType="com.csy.mybatis.po.User" 
        select="getUserById" column="user_id_fk">
        </association>
      
  </resultMap>
	
	<select id="findOrderUserLazyLoad" resultMap="findOrderUserLazyLoadResultMap">
		SELECT *
		FROM bs_order
	</select>
	
	<select id="getUserById" parameterType="int" resultType="user">
		SELECT * 
		FROM bs_user 
		WHERE id = #{id}
	</select>
</mapper>
```

---
## 一级缓存和二级缓存
![查询缓存](https://raw.githubusercontent.com/CSY111/note/master/images/mybatis/cache.PNG)

### 1. 一级缓存  
- 默认开启，不用配置
![一级缓存](https://raw.githubusercontent.com/CSY111/note/master/images/mybatis/local_cache.PNG)

### 2. 二级缓存  
![二级缓存](https://raw.githubusercontent.com/CSY111/note/master/images/mybatis/second_level_cache.PNG)

- 2.1 二级缓存总开关：在 mybatis-config.xml 中

```xml
<settings>
	<setting name="cacheEnabled" value="true"/>
</settings>
```

- 2.2 开启 **mabaits自带的** 二级缓存：在要使用二级缓存的相应的 mapper.xml 中

```xml
<mapper namespace="com.csy.mybatis.mapper.UserMapper">
	<cache />
	
	<select id="getUserById" parameterType="int" resultType="user">
		SELECT *
		FROM bs_user
		WHERE id = #{value};
	</select>
</mapper>
```

- 2.3 开启 **ehcache** 二级缓存：
  - 加入 jar 包
  - 在 mapper.xml 中

```xml
<mapper namespace="com.csy.mybatis.mapper.UserMapper">
	<cache type="org.mybatis.caches.ehcache.EhcacheCache"/>
	
	<select id="getUserById" parameterType="int" resultType="user">
		SELECT *
		FROM bs_user
		WHERE id = #{value};
	</select>
</mapper>
```
  - 在 classpath 下加入 ehcache.xml 配置文件

---
## <a name="logging">logging</a>
### 1. mybatis 的日志工厂会按照以下顺序搜寻并使用该日志
```
• SLF4J 
• Apache Commons Logging 
• Log4j 2 
• Log4j 
• JDK logging
```
### 2. 有些软件内嵌了日志。
比如 Tomcat, WebSphere 自带 Commons Logging ， 这样你配置的 Log4j 就会默认被 mybatis 忽略。要想使用 Log4j ，需要做额外的工作：
- 在 mybatis-config.xml 中，

```xml
  <configuration> 
     <settings> 
        ... 
        <setting name="logImpl" value="LOG4J"/> 
        ... 
     </settings> 
  </configuration> 
```
其他可用的值为： 

```
SLF4J, LOG4J, LOG4J2, JDK_LOGGING, COMMONS_LOGGING, 
    STDOUT_LOGGING, NO_LOGGING
```
* 2.1 加相应的 jar 包
* 2.2 创建 log4j.properties 文件，放到 **类路径** 或 **WEB-INF/lib** 下：

```properties
  # Global logging configuration 
  log4j.rootLogger=DEBUG, stdout 
  # MyBatis logging configuration... 
  log4j.logger.org.mybatis.example.BlogMapper=TRACE 
  # Console output... 
  log4j.appender.stdout=org.apache.log4j.ConsoleAppender 
  log4j.appender.stdout.layout=org.apache.log4j.PatternLayout 
  log4j.appender.stdout.layout.ConversionPattern=%5p [%t] - %m%n 
```

---
## <a name="selectKey">获取主键</a>

```xml
<insert id="insertUser" parameterType="user">
	insert into users(name, address, phone) values(#{name}, #{address},
	#{phone})
	<selectKey keyProperty="id" order="AFTER" resultType="Integer">
		select
		last_insert_id()
	</selectKey>
</insert>
```

1. 对于有自增功能的数据库来说，比如 mysql ， sqlserver ，执行 DML 语句之后才产生主键值，所以 order 的值为 **after**
2. 对于 oracle ， oreder 的值为 **before**
3. 获取主键的语句，也一定要有 **resultType**
4. 不同数据库获取主键的方式如下：
 
```
Cloudscape	: VALUES IDENTITY_VAL_LOCAL()
DB2	: VALUES IDENTITY_VAL_LOCAL()
DB2_MF	: 
SELECT IDENTITY_VAL_LOCAL() FROM SYSIBM.SYSDUMMY1
Use this value for DB2 on zOS (Main Frames) and, in some cases, iSeries (AS/400)
Derby	: VALUES IDENTITY_VAL_LOCAL()
HSQLDB	: CALL IDENTITY()
Informix	: select dbinfo('sqlca.sqlerrd1') from systables where tabid=1
MySql	: SELECT LAST_INSERT_ID()
SqlServer	: SELECT SCOPE_IDENTITY()
SYBASE	: SELECT @@IDENTITY
```

---
## <a name="mybatis_spring">与 spring 整合</a>
### 1. 整合后，由 spring 来管理 sqlSessionFactory ，applicationContext.xml ：
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
		http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
		
	<context:property-placeholder location="db.properties"/>	
		
		<!-- 配置 dbcp 数据源 -->
	<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource">
		<property name="driverClassName" value="${jdbc.driver}"></property>
		<property name="url" value="${jdbc.url}"></property>
		<property name="username" value="${jdbc.username}"></property>
		<property name="password" value="${jdbc.password}"></property>
		<property name="maxActive" value="${maxActive}"></property>
		<property name="maxIdle" value="${maxIdle}"></property>
	</bean>
	
	<bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
		<!-- 加载 mybatis 的配置文件 -->
		<property name="configLocation" value="mybatis/mybatis-config.xml"/> 
		
		<!-- 加载数据源 -->
		<property name="dataSource" ref="dataSource"/>
	</bean>
	
</beans>
```


### 2. 整合后，原始 dao 开发方法
- 2.1 dao 接口：

```java
public interface UserDao {
	public User findUserById(int id);
}
```

- 2.2 dao 实现类：

```java
public class UserDaoImpl extends SqlSessionDaoSupport implements UserDao {
	@Override
	public User findUserById(int id) {
		SqlSession session = this.getSqlSession();
		User user = session.selectOne("test.findUserById", id);
		return user;
	}
}
```
注意：
  - 整合后，不再通过构造函数获取 SqlSessionFactory ，再获取 SqlSession，而是由 ioc 容器通过属性注入的方式注入 SqlSessionFactory，再获取 SqlSession 。
  - 上面的操作一般通过将实现类继承 **SqlSessionDaoSupport** 来完成，于是可以直接在方法体内通过 **this.getSqlSession()** 来获取 SqlSession 对象。
  - SqlSession 对象不再需要手动关闭。

- 2.3 Mapper.xml 文件：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="test">
	<select id="findUserById" parameterType="int" resultType="user">
		select * from bs_user where id = #{id}
	</select>
</mapper>
```

- 2.4 测试类 UserDaoTest.java:

```java
public class UserDaoTest {
	private ApplicationContext ac;
	
	@Before
	public void setUp() {
		ac = new ClassPathXmlApplicationContext(
				"classpath:spring/applicationContext.xml");
	}
	
	@Test
	public void testFindUserById() {
		UserDao userDao = (UserDao) ac.getBean("userDao");
		User user = userDao.findUserById(1);
		System.out.println(user);
	}
}
```

### 3. 整合后， mapper 代理类开发方式
- 3.1 规范：在同一个包下放置 mapper 接口和 mapper 配置文件
![mapper 文件的规范](https://raw.githubusercontent.com/CSY111/note/master/images/mybatis/mapper_position.PNG)
- 3.2 mapper 接口：

```java
public interface UserMapper {
	public User findUserById(int id);
}
```
- 3.3 mapper.xml :

```xml
<mapper namespace="com.csy.ssm.mapper.UserMapper">
	<select id="findUserById" parameterType="int" resultType="user">
		select * from bs_user where id = #{id}
	</select>
</mapper>
```
- 3.4 applicationContext.xml ：
  - 3.4.1 一个一个地创建 mapper 代理对象 bean

```xml
<bean id="userMapper" class="org.mybatis.spring.mapper.MapperFactoryBean">
	<property name="mapperInterface" value="com.csy.ssm.mapper.UserMapper"/>
	<property name="sqlSessionFactory" ref="sqlSessionFactory"/>
</bean>
```
实际开发中，这样手工创建大量 mapper 代理是行不通的。
  - 3.4.2 通过扫描器 MapperScannerConfigurer 批量扫描，在 applicationContext.xml 中 ：

```xml
	<!-- mapper 批量扫描。从 mapper 包中扫描出 mapper 接口，自动创建 mapper 代理对象并在 spring 容器中注册 -->
	<bean class="org.mybatis.spring.mapper.MapperScannerConfigurer">
		<property name="basePackage" value="com.csy.ssm.mapper" />

		<!-- 若 spring 容器管理了多个 sqlSessionFactory ，则需要使用 sqlSessionFactoryBeanName 
			来指定使用哪一个 dataSource ，注意要使用 value 来指定，而不是 ref -->
		<property name="sqlSessionFactoryBeanName" value="sqlSessionFactory" />
	</bean>
```
  - 3.4.3 MapperScannerConfigurer 还可以在扫描 mapper 时进行过滤，** markerInterface** 指定父接口，**annotationClass** 指定注解的名称。


---
## <a name="autoGenerator">mybatis 逆向工程</a>
### <a name="useAutoGenerator">使用步骤</a>
1. 通过在 java 程序中运行 xml 文件来自动生成有关代码
  - 创建一个新 java 工程
  - 加入 jar 包：mybatis 包，数据库驱动包，mybatis-generator-core-*version*.jar
  - 从文档拷贝 xml 文件，并做相应修改：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE generatorConfiguration
  PUBLIC "-//mybatis.org//DTD MyBatis Generator Configuration 1.0//EN"
  "http://mybatis.org/dtd/mybatis-generator-config_1_0.dtd">
<generatorConfiguration>
	<!-- <classPathEntry location="/Program Files/IBM/SQLLIB/java/db2java.zip" 
		/> -->

	<context id="MysqlTables" targetRuntime="MyBatis3">
		<!-- <jdbcConnection driverClass="COM.ibm.db2.jdbc.app.DB2Driver" connectionURL="jdbc:db2:TEST" 
			userId="db2admin" password="db2admin"> </jdbcConnection> -->
		<jdbcConnection driverClass="com.mysql.jdbc.Driver"
			connectionURL="jdbc:mysql://localhost:3306/book_store" userId="root"
			password="">
		</jdbcConnection>

		<javaTypeResolver>
			<property name="forceBigDecimals" value="false" />
		</javaTypeResolver>

		<javaModelGenerator targetPackage="com.csy.ssm.po"
			targetProject=".\src">
			<!-- 是否让 schema 作为包的后缀 -->
			<property name="enableSubPackages" value="false" />
			<property name="trimStrings" value="true" />
		</javaModelGenerator>

		<sqlMapGenerator targetPackage="com.csy.ssm.mapper"
			targetProject=".\src">
			<property name="enableSubPackages" value="false" />
		</sqlMapGenerator>

		<javaClientGenerator type="XMLMAPPER"
			targetPackage="com.csy.ssm.mapper" targetProject=".\src">
			<property name="enableSubPackages" value="false" />
		</javaClientGenerator>

		<table tableName="bs_book"></table>
		<table tableName="bs_order_item"></table>
		<table tableName="bs_user"></table>
		<table tableName="bs_order" domainObjectName="Order">
			<property name="useActualColumnNames" value="false" />
			<generatedKey column="order_id" sqlStatement="MySql" identity="true" />
			<columnOverride column="order_id" property="orderId" />
			<columnOverride column="order_status" property="orderStatus" />
			<columnOverride column="order_num" property="orderNum" />
			<columnOverride column="order_time" property="orderTime" />
			<columnOverride column="order_amount" property="orderAmount" />
			<columnOverride column="user_id_fk" property="userIdFK" />
		</table>

		<!-- <table schema="DB2ADMIN" tableName="ALLTYPES" domainObjectName="Customer" 
			> <property name="useActualColumnNames" value="true"/> <generatedKey column="ID" 
			sqlStatement="DB2" identity="true" /> <columnOverride column="DATE_FIELD" 
			property="startDate" /> <ignoreColumn column="FRED" /> <columnOverride column="LONG_VARCHAR_FIELD" 
			jdbcType="VARCHAR" /> </table> -->
	</context>
</generatorConfiguration>
```

注意：
    *  **enableSubPackages** 默认 true ，指是否添加 schema 作为后缀名。
比如，你的方案名为 mysqladmin ，那么默认情况下包名就是 com.csy.ssm.mapper.mysqladmin 。当设为 false 时，就是 com.csy.ssm.mapper

    * **identity** 为 true ，先执行 DML ，用在 mysql 等中。
    * **identity** 为 false ，先要生成主键，用在 oracle 等中。
  - 创建一个 java 类，复制文档中的 java 代码：

```java
public class Main {
    	public static void main(String[] args) throws IOException,
			XMLParserException, InvalidConfigurationException, SQLException,
			InterruptedException {
    		List<String> warnings = new ArrayList<String>();
    		boolean overwrite = true;
    		File configFile = new File("generatorConfig.xml");
    		ConfigurationParser cp = new ConfigurationParser(warnings);
    		Configuration config = cp.parseConfiguration(configFile);
    		DefaultShellCallback callback = new DefaultShellCallback(overwrite);
    		MyBatisGenerator myBatisGenerator = new MyBatisGenerator(config,
    				callback, warnings);
    		myBatisGenerator.generate(null);
        
    	}
}
```
    - 从 java 代码中可知，xml 文件的文件名为 generatorConfig.xml

  * 将生成的 **com.csy.mybatis.po** 包的代码和 **com.csy.mybatis.mapper** 包的代码拷贝到自己的工程中。 

