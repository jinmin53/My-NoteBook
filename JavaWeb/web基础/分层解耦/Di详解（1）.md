![](G:\JavaWeb\asset\DI注入的三种方式.png)

# 依赖注入（DI）三种方式 超详细精讲

我先把**三种注入方式逐个拆解**（原理、代码、优缺点），最后直接告诉你：**实际开发到底选哪种、为什么、官方推荐是什么**。

先记住核心：

`@Autowired` 就是告诉 Spring：**把 IOC 容器里对应的 Bean，注入给当前对象**，三种只是注入的位置不同。

------

# 一、三种注入方式详解

## ① 属性注入

### 代码

```java
@RestController
public class UserController {
    // 直接打在私有成员变量上
    @Autowired
    private UserService userService;
}
```

### 原理

底层是Spring 利用**反射技术**，直接给 `private` 私有变量赋值。**注意：该方式是必须先完成当前类的对象实例化（构造方法执行完毕，对象创建出来），之后才执行属性注入。**

### 优点

- 代码**最简单、最简洁**，一行搞定，新手最爱写。

### 致命缺点（企业开发禁止使用）

1. **和 Spring 容器强耦合**：脱离 Spring 容器，手动`new UserController()`，`userService`直接是`null`，无法做单元测试。
2. **无法使用 final**：字段不能加`final`，依赖可以被修改，不安全。
3. **容易产生循环依赖**（A 依赖 B、B 依赖 A，直接报错）。
4. **依赖不强制**：不知道哪些依赖必须注入，代码可读性差。

------

## ② 构造函数注入（Spring 官方推荐，企业开发首选）

### 代码

```java
@RestController
public class UserController {
    // 加final，依赖不可变，线程安全
    private final UserService userService;

    @Autowired
    public UserController(UserService userService) {
        this.userService = userService;
    }
}
```

### 超级重要的小知识点

**Spring 4.3+ 版本**：如果类只有 1 个构造方法，`@Autowired`可以省略不写！

```java
// 最简企业写法（SpringBoot默认）
@RestController
public class UserController {
    private final UserService userService;

    // 不用写@Autowired！
    public UserController(UserService userService) {
        this.userService = userService;
    }
}
```

### 原理

**对象在创建的时候，就把依赖传入**，对象一出生，依赖就已经注入完成。

### 优点（全是企业看重的）

1. **强制依赖注入**：没有这个 Bean，对象根本创建不了，不会出现空指针。
2. **可以加 final**：依赖一旦注入，**不可修改**，线程安全。
3. **完全解耦 Spring**：手动`new UserController(userService)`也能运行，方便单元测试。
4. **避免循环依赖**：天然规避大部分循环依赖问题。
5. 代码规范、可读性强，一看就知道这个类必须依赖哪些东西。

### 缺点

- 代码比属性注入多几行（完全可以接受）。

------

## ③ Setter 注入

```java
@RestController
public class UserController {
    private UserService userService;

    @Autowired
    public void setUserService(UserService userService) {
        this.userService = userService;
    }
}
```

### 原理

先创建对象，再**调用 setter 方法**给成员变量赋值。

### 优点

适合 **可选依赖**（这个依赖可有可无，不是必须的）。

### 缺点

1. 依赖可以被修改，不安全。
2. 对象创建后，依赖可能还没注入，容易空指针。
3. 代码繁琐。

------

# 二、实际开发到底怎么选？（企业规范，直接背）

## 1. 95% 场景（Controller、Service、Dao 核心依赖）

✅ **优先使用：构造函数注入（官方强制推荐）**

- 所有必须的核心依赖（比如 Service 注入 Dao、Controller 注入 Service），**全部用构造器注入 + final**。
- SpringBoot 项目里，直接省略`@Autowired`，最简写法。

## 2. 只有一种情况用 Setter 注入

✅ **依赖是「可选的、非必须的」**

比如工具类、配置类，这个依赖可有可无，才用 setter 注入。

## 3. ❌ 绝对禁止：属性注入

企业开发规范里，**禁止使用属性注入**！

因为耦合高、不安全、难测试，Spring 官方明确不推荐。

------

# 三、最终企业标准写法

```java
@RestController
public class UserController {
    // final + 构造器注入，SpringBoot最优写法
    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }
}
```

------

# 四、一句话总结

- **属性注入**：简单但垃圾，禁止用
- **Setter 注入**：可选依赖才用
- **构造器注入**：**必选！企业标准、Spring 官方推荐、最优写法**