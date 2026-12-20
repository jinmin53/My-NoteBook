![](G:\JavaWeb\asset\IOC和DI.png)

# 分层解耦 通俗 + 专业完整讲解

先记住一句话核心：

**分层 = 代码按功能拆开；解耦 = 代码之间不互相绑死，改一处不影响其他地方**

我们先搞懂 2 个基础词，再结合三层架构 + Spring 的 IOC 思想，彻底讲透。

------

## 一、先搞懂：什么是耦合？什么是解耦？

### 1. 耦合（不好的写法）

**代码之间紧紧绑在一起，A 类直接 `new` B 类，改 B 类，A 类代码必须跟着改**，牵一发而动全身。

举你图里的反例：

```java
// Service层，自己手动new Dao实现类，硬绑定
public class UserServiceImpl implements UserService {
    // 直接写死 new UserDaoImpl()
    private UserDao userDao = new UserDaoImpl();
}
```

- 如果你以后想换 Dao 的实现类，必须修改这行代码
- Controller 里如果直接 `new UserServiceImpl()`，Service 换实现类，Controller 代码也要改，这就叫紧耦合，项目越大，维护越崩溃。

### 2. 解耦（好的写法）

**代码之间只通过「接口」沟通，不绑定具体实现类；对象交给外部容器管理，不用自己手动 new**

- 上层只调用接口，不关心底层是谁实现的
- 换实现类，上层代码一行不用改这就叫解耦。

------

## 二、分层解耦 = 两层含义（对应你图里的三层架构 + IOC 容器）

### 第一层：业务分层解耦（三层架构）

把后端代码强制分成 3 层，每层**只干自己的事**，层和层之间只通过**接口**交互：

1. `Controller` 只和 `Service` 接口打交道，不关心 Service 是谁实现的
2. `Service` 只和 `Dao` 接口打交道，不关心 Dao 是谁实现的
3. 上层永远不直接 `new` 下层的实现类

> 比如：Controller 调用 `UserService` 接口，而不是直接调用 `UserServiceImpl`
>
> 以后换 Service 实现类，Controller 完全不用动。

### 第二层：对象创建解耦（Spring 的 IOC 核心，就是你图里的控制反转）

**把「自己手动 new 对象」的控制权，交给 Spring 容器**，容器帮你创建对象、管理对象、注入对象，彻底解除代码之间的硬绑定。

这就是你图里的 3 个核心概念：

------

## 三、逐个拆解图中 3 个专业名词（必背）

### 1. 控制反转 IOC（Inversion Of Control）

> **通俗大白话：以前我们自己造对象，现在交给 Spring 容器造，控制权反转了**

- 以前（耦合）：我们自己在代码里 `new UserDaoImpl()`、`new UserServiceImpl()`，对象创建的**控制权在我们代码手里**
- 现在（解耦）：我们不 new 了，**Spring 容器自动帮我们创建对象**，控制权交给外部容器，这就叫**控制反转**

### 2. 依赖注入 DI（Dependency Injection）

> **通俗大白话：容器把你要用的对象，直接塞给你，不用你自己 new**

- Service 需要 Dao 对象 → Spring 容器创建好 Dao 对象，直接注入给 Service
- Controller 需要 Service 对象 → Spring 容器创建好 Service 对象，直接注入给 Controller
- 全程你不用写 `new`，容器帮你注入依赖，这就叫**依赖注入**

### 3. Bean 对象

> **通俗大白话：Spring 容器帮我们创建、管理的对象，统一叫 Bean**
>
> 你项目里的 `Controller`、`Service`、`Dao` 类，交给 Spring 管理后，全部都是 Bean。

## 四、结合你图里的代码，对比「耦合写法」和「分层解耦写法」

### ❶ 耦合写法（老式硬编码）

```java
public class UserServiceImpl implements UserService {
    // Service自己手动new Dao，绑死了，紧耦合
    private UserDao userDao = new UserDaoImpl();
}


@RestController
public class UserController {
    // Controller自己手动new Service，绑死了
    private UserService userService = new UserServiceImpl();
}
```

缺点：换 Dao/Service 实现类，必须修改代码，耦合严重。

### ❷ 分层解耦写法（Spring 框架写法，你图里的方式）

1. Dao、Service、Controller 交给 Spring 容器创建（IOC，控制反转）
2. Service 需要 Dao、Controller 需要 Service，由容器自动注入（DI，依赖注入）

```java
// Controller层：只声明接口，不用new，Spring注入
@RestController
public class UserController {
    // 依赖注入，Spring自动给我注入UserService的Bean
    @Autowired
    private UserService userService;
}

// Service层：只声明Dao接口，不用new，Spring注入
@Service
public class UserServiceImpl implements UserService {
    // 依赖注入Dao
    @Autowired
    private UserDao userDao;
}

// 持久层实现类，专用注解
@Repository
public class UserDaoImpl implements UserDao {
    // 数据库操作
}
```

- 上层只依赖**接口**，不绑定具体实现类
- 换 Dao/Service 实现类，只需要修改实现类代码，上层一行不用动，**彻底解耦**

## 五、分层解耦的最终好处（面试必背）

1. **降低耦合**：层与层之间、对象之间不绑死，修改一处不影响全局
2. **便于替换**：换数据库、换业务实现、换框架，只改对应层代码
3. **便于测试**：可以单独测试 Service、Dao 层，不用启动整个项目
4. **便于团队开发**：多人分工写不同层，互不干扰

------

## 六、一句话终极总结

**分层：把代码按功能拆开；解耦：把对象创建交给 Spring 容器，自动注入，不手动 new。**

# 注解底层关系（必记）

`@Component` 是**根注解**，表示：把当前类交给 Spring 容器管理，成为 Bean。

Spring 为了适配**三层架构**，给它衍生出 3 个**语义化专用注解**，**功能和 @Component 完全一样，只是名字不同，用来区分层级**：

- `@RestController` → 控制层（Controller）专属
- `@Service` → 业务层（Service 实现类）专属
- `@Repository` → 持久层 / 数据访问层（Dao 实现类）专属

> 简单记：**三层用专用注解，普通工具类用 @Component**