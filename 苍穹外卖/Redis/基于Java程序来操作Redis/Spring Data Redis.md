![](G:\苍穹外卖\assets\Redis的java客户端.png)

# Java 操作 Redis 的 3 种客户端

1. **Jedis**：原生客户端，直接发送 Redis 命令；**多线程不安全**，需要手动维护连接池。
2. **Lettuce**：SpringBoot2 默认底层驱动，基于 Netty 实现，支持异步，线程安全。
3. **Spring Data Redis**：**高层封装框架**，底层底层依赖 Jedis/Lettuce，封装了模板对象`RedisTemplate`，简化 Redis 编码，是 Spring 项目首选。

> 一句话：Spring Data Redis 不是独立驱动，是对底层客户端做封装，提供统一 API。



![](G:\苍穹外卖\assets\Spring Data Redis的使用方式（1）.png)

![](G:\苍穹外卖\assets\Spring Data Redis的使用方式（2）.png)

------



#### 补充说明：为什么我们要手动将`RedisTemplate`列为IOC容器对象？它不是spring框架提供的吗？那为啥`RedisConnectionFactory`作为形参可以不用手动列为Bean对象也能进行注入？

# 核心两点解释

## 1. RedisConnectionFactory 为什么不用写 @Bean 就能注入

**SpringBoot 的 Redis 自动配置（`RedisAutoConfiguration`）会自动创建 `RedisConnectionFactory` 的 Bean 放入 IOC 容器**。

只要你在`application.yml`中写了`spring.redis`连接配置（host、port、password），启动时自动配置类就自动实例化这个对象，放到 IOC 容器。

当我们写：

```java
@Bean
public RedisTemplate redisTemplate(RedisConnectionFactory factory){...}
```

这个`factory`是**方法入参依赖注入**：Spring 会去 IOC 容器里寻找类型匹配的 Bean，自动传进来，我们不需要自己定义这个 Bean。

## 2. RedisTemplate，Spring 本来也自带 Bean，为什么我们还要手动写 @Bean？

> SpringBoot 自动配置类里面，**本身就写好了 RedisTemplate 的 @Bean**，源码简化如下：

```java
@Bean
@ConditionalOnMissingBean(name = "redisTemplate")
public RedisTemplate<Object,Object> redisTemplate(RedisConnectionFactory factory){
    RedisTemplate<Object,Object> template = new RedisTemplate<>();
    template.setConnectionFactory(factory);
    // 默认使用JDK序列化器
    return template;
}
```

重点：`@ConditionalOnMissingBean`

含义：**只有容器里面不存在 redisTemplate 这个 Bean，Spring 才会创建默认版本**。

✅ 所以：

- 如果你**不自己写 RedisTemplate 的 @Bean**：Spring 自动创建默认 RedisTemplate，可以直接注入使用，程序不会报错。
- 默认模板的缺陷：**默认使用 JDK 序列化器**，存入 Redis 的 key 会变成`\xac\xed\x00\x05t\x00`这类二进制乱码，在 Redis 客户端很难查看。
- 我们手动写`@Bean`创建 RedisTemplate，并改成使用字符串序列化器，目的就是**覆盖掉 Spring 自带的默认 Bean**，手动修改序列化器，把 key和value 改成字符串序列化，解决乱码问题。

> 不是 Spring 没有提供 RedisTemplate，是**自带的版本序列化不好用，开发中我们自定义替换它**。

# 一句话精简总结

1. `RedisConnectionFactory`：自动配置一定会生成 Bean，容器里面一直存在，直接拿来注入。
2. `RedisTemplate`：Spring 自带 Bean，但是加了`@ConditionalOnMissingBean`；我们手动定义，就会覆盖默认实例，用来修改序列化规则。