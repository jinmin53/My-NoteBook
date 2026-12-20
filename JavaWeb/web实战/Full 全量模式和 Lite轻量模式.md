同学们，我们先思考一个问题： 既然加了 `@Bean` 就能把对象注册到容器里，那类上面加 `@Configuration` 还是 `@Component`，甚至什么都不加，好像都能注册成功？那为什么行业里写配置类，统一都用 `@Configuration`？

这不是多此一举，二者的底层行为天差地别。今天我们就把这个坑讲透，这也是面试里非常高频的考点。

------

### 一、先给大家一个生活化的类比

我们把 IOC 容器比作一个**零件仓库**，单例 Bean 就是仓库里只存放一份的零件：

- `@Configuration` 配置类 = **带仓管员的窗口** 你每次来领零件，仓管员先去仓库查：已经有了，就直接拿现成的给你，绝对不会再造新的。
- `@Component` 配置类 = **没有仓管员的普通车间** 你每次喊一声要零件，工人直接当场给你造一个新的，根本不管仓库里有没有。

二者的核心区别，就在于**调用类内部的 @Bean 方法时，会不会遵守单例规则**。

------

### 二、我们用代码做个对比实验

大家看这段非常简单的配置类代码，我们分别给类加上 `@Configuration` 和 `@Component`，看运行结果有什么不同。

```java
public class AppConfig {

    @Bean
    public User user() {
        System.out.println("👉 执行了 user() 方法，创建了一个新 User 对象");
        return new User();
    }

    @Bean
    public Order order() {
        // 在一个 @Bean 方法里，调用另一个 @Bean 方法
        User u = user();
        System.out.println("👉 执行了 order() 方法");
        return new Order(u);
    }
}
```

#### 情况 1：类上加 `@Configuration`

启动容器，控制台输出：

```
👉 执行了 user() 方法，创建了一个新 User 对象
👉 执行了 order() 方法
```

`user()` 方法**只执行了 1 次**。 哪怕 `order()` 方法里主动调用了 `user()`，也不会重新创建对象，而是直接从容器里取出已有的单例 Bean。

#### 情况 2：类上加 `@Component`（或者不加注解）

启动容器，控制台输出：

```
👉 执行了 user() 方法，创建了一个新 User 对象
👉 执行了 user() 方法，创建了一个新 User 对象
👉 执行了 order() 方法
```

`user()` 方法**执行了 2 次**，创建了两个完全不同的 User 对象。 容器里注册了一个 User Bean，`order()` 内部调用又 new 了一个新的，单例直接被破坏了。



### 注意：

**如果 AppConfig 既不加 `@Configuration`，也不加 `@Component`，默认包扫描下：AppConfig 本身不会成为 Spring Bean，同时里面的 `@Bean` 方法也不会生效，user、order 这两个 Bean 都注册不进容器**

### 补充两个关键点（结合你这段代码）

想要 `@Bean` 被扫描识别，承载 @Bean 方法的类本身必须先被 Spring 注册成 Bean：

- 方式一：打上 `@Configuration`（Full 模式，会生成 CGLIB 代理，`order()`里调用`user()`会拿到容器里单例的 user，不会重复 new User，这就是你这段代码想要的效果）
- 方式二：打上 `@Component`（Lite 轻量模式，不会生成代理，`order()`里直接调用`user()`就是普通 Java 方法调用，每次都会`new User()`，会创建多个 User 对象）

简单一句话：包扫描场景下，**类本身都没被 Spring 托管，类里面的 @Bean 自然不会被解析**。

------



### 三、底层本质：有没有被代理增强

为什么会有这个区别？核心就在一行规则：

**加了 `@Configuration` 的类，Spring 会给它做 CGLIB 动态代理增强；加 `@Component` 的类，就是一个普通的类，不会被代理。**

- 有代理：代理对象会拦截所有 `@Bean` 方法。每次调用方法，先去容器里找有没有现成的单例，有就直接返回，没有才执行方法创建。
- 没代理：`@Bean` 方法就是普通的 Java 方法。调用一次就执行一次，执行一次就 new 一次，和我们自己写的普通方法没有任何区别。

这就是 Full 全量模式和 Lite 轻量模式的本质区别。

### 模式对应关系

- **Full 全量模式（完整代理模式）**：类上加了 **`@Configuration`** 注解，且保持默认属性 `proxyBeanMethods = true`
- Lite 轻量模式（非代理模式）：
  1. 类上加了 `@Component`、`@Service`、`@Controller` 等普通组件注解
  2. 或者 `@Configuration(proxyBeanMethods = false)` 手动关闭代理的配置类