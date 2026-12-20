同学们好，今天我们把 Spring 里两个高频依赖注入注解 `@Autowired` 和 `@Resource` 讲透。两者都能完成 Bean 的注入，但设计来源、匹配逻辑、使用方式都有明显差异，我们逐个拆解，每个注解都搭配可直接运行的代码示例。

### 一、@Autowired：Spring 原生注入注解

#### 1. 基本背景

`@Autowired` 是 Spring 框架自己推出的注解，属于 Spring 原生能力，由 `AutowiredAnnotationBeanPostProcessor` 负责解析执行。它和 Spring 容器深度绑定，只能在 Spring 生态中使用。

#### 2. 匹配规则：默认按类型，多实例按名称兜底

它的注入优先级是**类型优先**，执行流程：

1. 先去 Spring 容器中查找和属性类型完全匹配的 Bean；
2. 如果只找到 1 个，直接注入成功；
3. 如果找到多个同类型 Bean，会自动切换为**按名称匹配**—— 用属性的变量名作为 Bean 的 id 去匹配；
4. 如果按名称也匹配不到唯一实例，就会抛出 `NoUniqueBeanDefinitionException` 异常，项目启动失败。

如果想手动指定 Bean 名称，需要搭配 `@Qualifier` 注解使用。

#### 3. 核心属性

只有一个 `required` 属性，默认值为 `true`：

- `required = true`：必须注入成功，找不到对应 Bean 直接启动报错；
- `required = false`：找不到 Bean 时属性赋值为 `null`，不影响程序启动。

#### 4. 代码示例

##### 基础场景：单个实现类

定义接口与实现类：

```java
public interface OrderDao {
    void insert();
}
@Repository
public class OrderDaoImpl implements OrderDao {
    @Override
    public void insert() {
        System.out.println("新增订单");
    }
}
```

业务层注入：

```java
@Service
public class OrderService {
    @Autowired
    private OrderDao orderDao;

    public void createOrder() {
        orderDao.insert();
    }
}
```

容器中只有一个 `OrderDao` 类型的 Bean，直接按类型匹配注入。

##### 复杂场景：多个同类型实现类

当接口有两个实现类时：

```java
@Repository("orderDaoMysql")
public class OrderDaoMysql implements OrderDao {
    @Override
    public void insert() {
        System.out.println("MySQL 写入订单");
    }
}
@Repository("orderDaoRedis")
public class OrderDaoRedis implements OrderDao {
    @Override
    public void insert() {
        System.out.println("Redis 写入订单");
    }
}
```

方式一：通过变量名匹配 Bean id

```java
@Service
public class OrderService {
    @Autowired
    private OrderDao orderDaoMysql;
}
```

按类型匹配到两个 Bean，这时候会自动降级为按名称匹配，变量名 `orderDaoMysql` 和 Bean id 一致，注入成功。

方式二：配合 `@Qualifier` 强制指定名称

```java
@Service
public class OrderService {
    @Autowired
    @Qualifier("orderDaoRedis")
    private OrderDao orderDao;
}
```

通过 `@Qualifier` 显式指定 Bean id，优先级高于变量名。

##### 非强制注入：required=false

```java
@Service
public class OrderService {
    @Autowired(required = false)
    private OrderDao orderDao;
}
```

容器中不存在 `OrderDao` 类型 Bean 时，`orderDao` 为 `null`，项目正常启动。

------

### 二、@Resource：Java 官方规范注入注解

#### 1. 基本背景

`@Resource` 来自 Java 官方的 JSR-250 规范，不属于 Spring 特有，由 `CommonAnnotationBeanPostProcessor` 负责解析。只要是支持 JSR-250 规范的 IoC 容器都能使用，和框架的耦合度更低。

注意：Java 8 及之前包名为 `javax.annotation.Resource`，Spring Boot 3+ / Jakarta EE 后变为 `jakarta.annotation.Resource`。

#### 2. 匹配规则：默认按名称，找不到再按类型

它的注入优先级是**名称优先**，匹配规则分四种情况：

1. 同时指定 `name` 和 `type`：严格按照名称 + 类型双重匹配，任意一个不匹配就报错；
2. 只指定 `name`：仅按 Bean 名称匹配；
3. 只指定 `type`：仅按 Bean 类型匹配；
4. 不指定任何属性：默认用变量名作为 Bean id 匹配，匹配不到再按类型匹配。

#### 3. 核心属性

- `name`：指定目标 Bean 的名称（id）
- `type`：指定目标 Bean 的类型

#### 4. 代码示例

沿用上面两个实现类的场景。

##### 默认用法：名称优先，类型兜底

```java
@Service
public class OrderService {
    @Resource
    private OrderDao orderDaoMysql;
}
```

默认拿变量名 `orderDaoMysql` 作为 Bean id 匹配，找到直接注入。 如果变量名改为 `orderDao`，按名称找不到对应 Bean，就会降级为按 `OrderDao` 类型匹配，此时匹配到两个实例，会抛出异常。

##### 显式指定名称

```java
@Service
public class OrderService {
    @Resource(name = "orderDaoRedis")
    private OrderDao orderDao;
}
```

直接通过 `name` 属性指定 Bean id，和变量名无关。

##### 显式指定类型

```java
@Service
public class OrderService {
    @Resource(type = OrderDaoMysql.class)
    private OrderDao orderDao;
}
```

只按指定的类型匹配。

##### 名称 + 类型双重约束

```java
@Service
public class OrderService {
    @Resource(name = "orderDaoMysql", type = OrderDaoMysql.class)
    private OrderDao orderDao;
}
```

名称和类型必须同时匹配，才会注入成功。

------

### 三、核心区别总结

1. **规范归属不同**`@Autowired` 是 Spring 框架自定义的注解，仅 Spring 生态可用，框架耦合度高；`@Resource` 是 Java JSR-250 官方标准，通用型更强，可在不同 IoC 容器间迁移。
2. **默认匹配逻辑不同**`@Autowired` 默认**按类型匹配**，多实例时才按变量名兜底；`@Resource` 默认**按名称匹配**，名称匹配失败时才按类型兜底。
3. **指定名称的方式不同**`@Autowired` 自身无法指定 Bean 名称，必须配合 `@Qualifier` 注解使用；`@Resource` 自带 `name` 属性，直接就能指定 Bean 名称，写法更简洁。
4. **属性能力不同**`@Autowired` 只有 `required` 一个属性，控制注入是否强制；`@Resource` 提供 `name`、`type` 两个属性，匹配规则更灵活，且没有 `required` 开关，匹配失败直接抛异常。
5. **底层处理器不同**`@Autowired` 由 `AutowiredAnnotationBeanPostProcessor` 解析；`@Resource` 由 `CommonAnnotationBeanPostProcessor` 解析，执行链路有差异。

------

### 四、日常开发选择建议

- 项目完全基于 Spring / Spring Boot 开发时，优先用 `@Autowired`，和 Spring 生态的适配性更好；
- 希望代码降低对 Spring 的依赖、追求规范通用性时，选择 `@Resource`；
- 一个接口对应多个实现类的场景下，`@Resource` 直接写 `name` 更简洁，`@Autowired` 需要额外搭配 `@Qualifier`。