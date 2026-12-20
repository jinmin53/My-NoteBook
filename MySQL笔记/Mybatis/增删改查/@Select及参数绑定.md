![](G:\MySQL笔记\assets\Mybatis（@Select）.jpg)

补充：**当返回值是单个对象（不是 List）时，MyBatis 的行为是：**
**查到记录 → 封装成 User 对象返回**
**没查到记录 → 直接返回 null（不会给你 new 一个空对象）**

但如果返回类型是 List<User>，查不到时返回的是空集合而不是 null；但单对象查询查不到就是 null。

# 📚 MyBatis 参数绑定课堂讲解：@Param 注解的核心规则与规范

同学们，我们今天专门解决大家最容易混淆的 MyBatis 参数绑定问题：

- 为什么有的 Mapper 方法要加`@Param`，有的不用？
- `#{}`里的名字，到底要和谁保持一致？

------

## 一、先搞懂底层逻辑：MyBatis 是怎么把参数传给 SQL 的？

MyBatis 执行 SQL 时，核心任务是**把 Java 方法的参数值，精准绑定到 SQL 语句的`#{}`占位符中**。它的绑定规则，取决于两个关键前提：

1. 方法的参数数量（1 个还是多个）；
2. 编译环境是否保留方法形参名（老项目或者是使用阿里云骨架来创建的SpringBoot项目默认不保留，SpringBoot 官方骨架默认开启）。

------

## 二、分场景拆解：什么时候需要加`@Param`？

### 场景 1：单个参数（比如删除用户的`deleteById(Integer id)`）

#### 规则：

当 Mapper 方法**只有 1 个参数**时，MyBatis 会自动把这个唯一的参数值，绑定到 SQL 的`#{}`中，**不校验`#{}`里的名字**。

#### 举个例子：

```java
// 写法1：和形参名一致（推荐，可读性好）
@Delete("delete from user where id = #{id}")
public void deleteById(Integer id);

// 写法2：随便写名字（也能运行，但不推荐）
@Delete("delete from user where id = #{随便写个名字}")
public void deleteById(Integer id);

// 写法3：加@Param（推荐，企业规范）
@Delete("delete from user where id = #{userId}")
public void deleteById(@Param("userId") Integer id);
```

#### 结论：

单个参数场景下，**不加`@Param`也能正常运行**，但是在真实的企业开发中即便参数只有一个，也建议添加上`@Param`注解。



### 场景 2：多个参数（比如查询用户的`findByUsernameAndPassword(String username, String password)`）

#### 问题：

当方法有**多个形参**时，MyBatis 默认按参数的顺序，给它们起临时名字：`param1`、`param2`、`param3`...，直接导致两个问题：

1. 使原来`#{username}`、`#{age}`等定义会直接失效，SQL 里只能写`#{param1}`、`#{param2}`，可读性极差；
2. 如果项目没开启`-parameters`编译参数（老项目常见），那么在**把`Java`文件编译成`class`文件时并不会保留方法的形参名称，所以直接写`#{username}`会报错，提示找不到参数。**只有当开启了`-parameters`编译参数才会进行保留**（基于Spring官方骨架创建的项目是会默认开启`-parameters`）**
3. ![](G:\MySQL笔记\assets\parameters（编译后保留形参名）.jpg)

#### 两种解决方式：

##### 方式 1：加`@Param`注解（推荐，规范写法）

给每个参数贴标签，`#{}`里的名字和`@Param`的`value`一致，和形参名无关：

```java
@Select("select * from user where username=#{username} and password=#{password}")
public User findByUsernameAndPassword(
    @Param("username") String username, 
    @Param("password") String password
);
```

- 好处：不受编译环境影响，可读性强，后续扩展方便。

##### 方式 2：依赖 SpringBoot 的`-parameters`编译参数（不推荐，有前提）

SpringBoot 官方骨架默认开启了这个配置，编译后会保留方法形参名，所以可以直接用形参名绑定：

```java
@Select("select * from user where username=#{username} and password=#{password}")
public User findByUsernameAndPassword(String username, String password);
```

- 风险：如果项目换了环境（比如老的非 SpringBoot 项目），或者配置被修改，直接报错，维护成本高。



## 三、重点答疑：老师为什么要求「统一加`@Param`」？

虽然单个参数可以不加，但老师要求所有方法统一加注解，是出于**团队规范和长期维护**的考虑，核心原因有 3 个：

1. **不受环境差异影响**

   不管项目有没有开`-parameters`配置，加了`@Param`都能正常运行，避免换环境、换项目时出现莫名的参数绑定错误。

   

2. **代码可读性拉满**

   别人看 SQL 里的`#{username}`，一眼就知道这个参数的含义，不用再去翻 Mapper 接口的方法签名，减少沟通成本。

   

3. **避免后续扩展踩坑**

   很多同学写方法时是单个参数，后续业务迭代需要加参数，这时候如果没加`@Param`，直接就会报错。提前养成加注解的习惯，能避免后续的维护风险。

   