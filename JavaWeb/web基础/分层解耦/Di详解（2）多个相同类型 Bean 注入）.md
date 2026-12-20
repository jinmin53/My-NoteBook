

![](G:\JavaWeb\asset\多个相同的bean对象注入失败的问题.png)

# 一、先快速回顾：依赖注入的 3 种方式（精简版）

1. **属性注入**：`@Autowired` 直接打在成员变量上，写法最简单，但耦合度高、企业不推荐。
2. **Setter 注入**：`@Autowired` 打在 setter 方法上，适合**可选依赖**（可有可无）。
3. **构造器注入**：`@Autowired` 打在构造方法上，**Spring 官方 & 企业首选**，可加`final`保证依赖不可变、线程安全。

------

# 二、核心问题：多个相同类型 Bean 注入报错

## 1. 原理

`@Autowired`**默认按照【类型（byType）】注入**。

如果一个接口有**多个实现类**（比如 `UserService` 有 `UserServiceImpl`、`UserServiceImpl2` 两个实现类），两个类都加了 `@Service`，都会被 Spring 放入 IOC 容器。

此时 Spring 发现：**要注入`UserService`，但容器里有 2 个同类型 Bean，不知道选哪个**，直接报 PPT 里的错误：

> required a single bean, but 2 were found

## 2. 问题场景

```java
// 两个实现类，都是UserService类型，都放入容器
@Service
public class UserServiceImpl implements UserService {}

@Service
public class UserServiceImpl2 implements UserService {}

// 注入时，Spring不知道注入哪一个UserService接口中的哪一个实现类对象
@RestController
public class UserController {
    @Autowired
    private UserService userService; // 直接报错！
}
```

------

# 三、3 种解决方案（完全对应 PPT）

## 方案一：`@Primary` 全局优先（最简单）

### 作用

标记**某一个实现类为「首选 Bean」**，全局所有地方注入该类型时，优先选这个。

### 位置

加在**实现类的类上**，配合`@Service`。

### 代码

```java
// 标记这个Bean为优先
@Primary
@Service
public class UserServiceImpl implements UserService {}

// 另一个不加@Primary
@Service
public class UserServiceImpl2 implements UserService {}
```

### 特点

- 全局生效，所有注入`UserService`的地方，都会优先注入`UserServiceImpl`
- 适合：**项目中大部分场景都要用这个实现类**

------

## 方案二：`@Qualifier` 精准指定（局部生效）

### 作用

配合`@Autowired`，**精准指定要注入的 Bean 名称（beanName）**，Spring 就不会选错。

### Bean 名称规则（必记）

类名首字母小写：`UserServiceImpl` → `userServiceImpl`

### 位置

和`@Autowired`一起，打在**注入的变量 / 构造参数上**。

### 代码（属性注入）

```java
@RestController
public class UserController {
    @Autowired
    // 指定注入名称为 userServiceImpl 的Bean
    @Qualifier("userServiceImpl")
    private UserService userService;
}
```

### 构造器注入写法（企业标准）

```java
@RestController
public class UserController {
    private final UserService userService;

    public UserController(@Autowired @Qualifier("userServiceImpl") UserService userService) {
        this.userService = userService;
    }
}
```

### 特点

- 只对**当前这一处注入**生效，不影响全局
- 适合：**只有某个地方需要指定特定实现类**

------

## 方案三：`@Resource` 按名称注入（Java 原生注解）

### 作用

`@Resource` 是 Java 自带注解，**默认直接按 Bean 名称注入**，不需要`@Autowired`。

### 格式

```java
@Resource(name = "bean名称")
```

### 代码

```java
@RestController
public class UserController {
    // 直接指定注入 userServiceImpl
    @Resource(name = "userServiceImpl")
    private UserService userService;
}
```

### 和`@Autowired`的核心区别

1. `@Autowired`：Spring 注解，**默认按类型注入**，配合`@Qualifier`按名称
2. `@Resource`：是Java 原生（Java EE）注解，**默认按名称注入**，找不到再按类型

------

# 四、3 种方案使用场景总结（直接背）

1. **全局默认选一个** → 用 `@Primary`（最简单）
2. **局部单独指定** → 用 `@Autowired + @Qualifier`（最灵活）
3. **直接按名称注入** → 用 `@Resource`

------

# 五、一句话核心总结

- `@Autowired` 默认按**类型**注入，多个同类型 Bean 会冲突；
- 全局优先用`@Primary`，局部精准用`@Qualifier`，直接按名用`@Resource`。



------







## 补充：：**使用构造器注入**、**Setter 注入** 下，`@Qualifier` 和 `@Resource` 的**正确书写位置**！

## （这是新手最容易写错的点，我直接给你标准代码 + 核心规则）

# 核心前置规则（必背）

1. **`@Qualifier`**：必须配合 `@Autowired` 使用，**不能单独用**
2. **`@Resource`**：Java 原生注解，**不支持构造器注入**！只能用在 属性 / Setter 方法 上
3. 构造器注入：**只能用 `@Qualifier`**
4. Setter 注入：`@Qualifier` / `@Resource` 都能用

------

# 一、构造器注入（企业首选）

### 写法：`@Qualifier` 写在 构造方法的参数上

```java
@RestController
public class UserController {
    private final UserService userService;

    // 1. 完整版：@Autowired + @Qualifier 写在参数前
    @Autowired
    public UserController(@Qualifier("userServiceImpl") UserService userService) {
        this.userService = userService;
    }
}
```

### 省略写法：

```java
@RestController
public class UserController {
    private final UserService userService;

    // 2. 极简版（Spring4.3+）：省略@Autowired，只留@Qualifier
    public UserController(@Qualifier("userServiceImpl") UserService userService) {
        this.userService = userService;
    }
}
```



### ❌ 禁止写法（构造器中 **绝对不能用 @Resource**）

```java
// 错误！@Resource不支持构造器注入！
public UserController(@Resource(name = "userServiceImpl") UserService userService) {
}
```

------

# 二、Setter 注入

## 方式 1：使用 `@Autowired + @Qualifier`

`@Qualifier` 写在 **Setter 方法的参数上**

```java
@RestController
public class UserController {
    private UserService userService;

    @Autowired
    public void setUserService(@Qualifier("userServiceImpl") UserService userService) {
        this.userService = userService;
    }
}
```

## 方式 2：使用 `@Resource`（推荐，最简单）

`@Resource` 直接写在 **Setter 方法上**

```java
@RestController
public class UserController {
    private UserService userService;

    // 直接标注在set方法上，指定bean名称
    @Resource(name = "userServiceImpl")
    public void setUserService(UserService userService) {
        this.userService = userService;
    }
}
```

------

# 三、终极总结（一张表背会）

|    注入方式     | 支持 @Qualifier | 支持 @Resource |              书写位置               |
| :-------------: | :-------------: | :------------: | :---------------------------------: |
| **构造器注入**  |     ✅ 支持      |  ❌ **不支持**  |         构造方法**参数**上          |
| **Setter 注入** |     ✅ 支持      |     ✅ 支持     | Setter**参数**上 / Setter**方法**上 |

------

# 四、企业开发标准写法

### 1. 构造器注入（首选）

```java
@RestController
public class UserController {
    private final UserService userService;

    public UserController(@Qualifier("userServiceImpl") UserService userService) {
        this.userService = userService;
    }
}
```

### 2. Setter 注入

```java
@Resource(name = "userServiceImpl")
public void setUserService(UserService userService) {
    this.userService = userService;
}
```

