![](G:\JavaWeb\asset\@Component注解的衍生注解.png)

## 通过开发工具`idea`的断点调试，在`Spring IOC`容器中查看所有的对象

![](G:\JavaWeb\asset\在idea中查看IOC容器中的对象.png)

# 一、核心：IOC 容器中对象（Bean）的命名规则

Spring 规定：**所有交给 IOC 容器管理的对象，都有一个唯一的名字（beanName）**

命名规则分 **3 种**，99% 的场景用第一种！

## 1. 默认命名规则（标准规则，最常用）

如果**只加注解，不自定义名字**：

```
类名的首字母小写，其余不变
```

✅ 举例（对应咱们的三层架构）：

|        类名         |      注解       | IOC 容器中的对象名（beanName） |
| :-----------------: | :-------------: | :----------------------------: |
|   UserController    | @RestController |         userController         |
|   UserServiceImpl   |    @Service     |        userServiceImpl         |
|     UserDaoImpl     |   @Repository   |          userDaoImpl           |
| UserUtils（工具类） |   @Component    |           userUtils            |

------

## 2. 特殊命名规则（冷门，了解即可）

如果**类名前两个字母都是大写**，Spring 不会修改名字，**直接用类名作为 beanName**

✅ 举例：

|   类名    |    注解    | 容器中的对象名 |
| :-------: | :--------: | :------------: |
| UUIDUtils | @Component |   UUIDUtils    |
| HTTPUtil  | @Component |    HTTPUtil    |

------

## 3. 自定义命名（手动指定，推荐）

你可以在注解里**手动指定对象名**，覆盖默认规则：

```java
// 自定义beanName：myUserService
@Service("myUserService")
public class UserServiceImpl implements UserService { ... }

// 自定义beanName：userApi
@RestController("userApi")
public class UserController { ... }
```



------

![](G:\JavaWeb\asset\@ComponentScan注解扫描.png)

# 二、组件扫描 `@ComponentScan` 超详细精讲

结合我们前面学的 **IOC 容器、四大注解（`@Component`/`@Service`/`@Repository`/`@RestController`）**，我用最直白的话，把组件扫描讲透，同时把新手最容易踩的坑一次性讲明白。

------

## 一、核心一句话（先记死）

`@Component`、`@Service`、`@Repository`、`@RestController` 这四大注解，只是给类「贴标签」；

必须被 `@ComponentScan`（组件扫描）扫描到，Spring 才会把它创建成 Bean、放入 IOC 容器。

不扫描 = Spring 看不见 = 注解不生效！

### 通俗比喻

- 四大注解：给类贴个牌子「我要被 Spring 管理」
- `@ComponentScan`：Spring 的「扫描仪」，专门去找带牌子的类
- 没有扫描仪，牌子贴了也白贴，Spring 找不到你这个类

------

## 二、`@SpringBootApplication` 和 `@ComponentScan` 的关系（PPT 重点）

### 1. 底层真相

`@SpringBootApplication` 是一个**复合注解**，它里面自带了 3 个核心注解：

```
@Configuration          // 标记当前类是配置类
@EnableAutoConfiguration // 开启SpringBoot自动配置
@ComponentScan           // ✅ 自带组件扫描！！！
```

**所以我们写 SpringBoot 项目，根本不用手动写 `@ComponentScan`，启动注解已经帮我们开启了扫描。**

### 2. 默认扫描范围（最重要！考试 / 开发必背）

> **默认扫描范围：启动类所在的包，以及它下面所有的子包**

#### 举个标准三层架构例子：

```
com.itheima.demo  ← 启动类放在这个包
├─ controller     ← 子包，被扫描
│  └─ UserController(@RestController)
├─ service        ← 子包，被扫描
│  └─ UserServiceImpl(@Service)
└─ dao            ← 子包，被扫描
   └─ UserDaoImpl(@Repository)
```

- 启动类在 `com.itheima.demo`

- 下面的 `controller`、`service`、`dao` 都是它的子包

- 所有带注解的类，**全部会被自动扫描，创建 Bean**

  

## 三、手动配置 `@ComponentScan`（超出默认范围时用）

如果你的类不在启动类的包及其子包下，就要**手动指定扫描包路径**。

### 用法 1：扫描单个包

直接加在**启动类**上：

```java
@SpringBootApplication
// 手动指定扫描com.other包
@ComponentScan("com.other")
public class DemoApplication {
}
```

### 用法 2：扫描多个包

```java
@SpringBootApplication
// 同时扫描两个包
@ComponentScan({"com.itheima.demo", "com.other"})
public class DemoApplication {
}
```

> 注意：手动写了 `@ComponentScan`，**默认的自动扫描会失效**，必须手动把所有要扫描的包全部写进去。

------

## 五、完整执行流程（串联 IOC 全流程）

1. 项目启动，SpringBoot 触发自带的 `@ComponentScan` 组件扫描
2. 扫描启动类所在包 + 子包，找到所有带四大注解的类
3. IOC 容器（控制反转）：自动创建这些类的 Bean 对象
4. DI 依赖注入：通过`@Autowired`自动注入对象
5. 实现分层解耦

------

## 六、核心总结（必背）

1. **四大注解只是标记，必须被组件扫描才生效**
2. SpringBoot 启动注解 `@SpringBootApplication` 自带 `@ComponentScan`，不用手动写
3. **默认扫描范围：启动类所在包 + 所有子包**
4. 启动类必须放在**最外层根包**，否则子包扫描不到
5. 跨包扫描，手动使用 `@ComponentScan("包路径")` 指定