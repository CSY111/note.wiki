# <span id="mybatis">Mybatis</span>
* <a href="#whatismybatis">什么是 mybatis</a>
* <a href="#importantOBJ">几个核心对象对象的作用域和生命周期</a>
  * <a href="#SqlSessionFactoryBuilder">SqlSessionFactoryBuilder</a>
  * <a href="#SqlSessionFactory">SqlSessionFactory</a>
  * <a href="#SqlSession">SqlSession</a>
  * <a href="#MapperIns">Mapper Instance</a>
* <a href="#config">配置文件</a>
  * <a href="#globalConfig">全局配置文件结构</a>
  * <a href="#properties">properties</a>
  * <a href="#settings">settings</a>
  * <a href="#typeAlias">typeAlias</a>
  * <a href="#typeHandler">typeHandler</a>
  * <a href="#enum">处理 enum</a>
  * <a href="#objectFactory">objectFactory</a>
  * <a href="#plugins">plugins</a>
  * <a href="#environments">environments</a>
* <a href="#dynamicSql">Dynamic SQL</a>
  * <a href="#if">if</a>
  * <a href="#choose">choose (when, otherwise)</a>
  * <a href="#trim">trim (where, set)</a>
  * <a href="#foreach">foreach</a>
  * <a href="#bind">bind</a>
  * <a href="#multi-db">multi-db vendor support</a>
  * <a href="#pluggable_script">pluggable scripting languages for dynamic SQL</a>
  * <a href="#logging">logging</a>

 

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

### <a name="foreach">4. foreach</a>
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

- 2.1 开启 **mabaits自带的** 二级缓存：在 mapper.xml 中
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

- 2.2 开启 **ehcache** 二级缓存：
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