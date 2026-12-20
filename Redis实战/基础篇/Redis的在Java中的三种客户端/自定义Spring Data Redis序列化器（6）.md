![](G:\Redis实战\assets\spring data redis默认序列化方式.png)

同学们，我们今天把「为什么必须修改 RedisTemplate 的默认序列化器」这个问题讲透。这是 Spring Data Redis 生产环境的第一配置项，几乎所有项目都会做这个自定义改造，核心原因就是**默认的 JDK 序列化完全不满足生产环境的可读性、运维性和兼容性要求**。

------

### 一、先看默认方案：JDK 序列化的致命问题

RedisTemplate 出厂默认，对 key 和 value 全部使用 `JdkSerializationRedisSerializer`，也就是基于 Java 原生的 JDK 序列化机制。对应第一张图里的现象：不管是 key 还是 value，存到 Redis 里全是 `\xAC\xED\x00\x05...` 这种二进制乱码。

它有三个不可接受的缺陷：

1. **可读性完全为零** 不管是 key 还是 value，人类完全无法识别内容。运维排查问题时，在 Redis 客户端里根本看不出这是什么 key、存了什么数据，完全黑盒。
2. **内存占用更大** JDK 序列化会携带大量类元数据、序列化头信息，同样的内容，体积比 JSON 大 30% 以上，百万级 key 下会浪费大量 Redis 内存。
3. **只能 Java 语言解析** JDK 序列化是 Java 语言专属协议，只有 Java 程序能反序列化。如果项目里有 Python、Go 等其他语言的服务，完全无法读取这些数据，跨语言兼容性为零。
4. **类变更容错性极差** 只要实体类加个字段、改个字段名，之前序列化的数据就会反序列化失败，版本兼容性非常差。

更致命的是**key 也被序列化成乱码**：Redis 所有的运维命令（KEYS、SCAN、批量删除前缀）都是基于字符串匹配的，乱码的 key 会导致所有手动运维操作全部失效，出了问题根本没法排查和修复。

![](G:\Redis实战\assets\StringRedisSerializer和JsonRedisSerializer序列化器.png)

### 二、将 key 改成使用 String 序列化器

对应配置里的这两行：

```java
redisTemplate.setKeySerializer(RedisSerializer.string());
redisTemplate.setHashKeySerializer(RedisSerializer.string());
```

核心原因只有一个：**Redis 的 key 本质就是字符串语义，必须保证人类可读、可运维**。

- 改成 `StringRedisSerializer` 后，所有 key 都会以纯文本形式存入 Redis，和我们手动在 redis-cli 里写的 key 完全一致。
- 可视化工具里能清晰看到层级结构，支持前缀匹配、批量查询、手动删除等所有运维操作。
- Hash 结构的 field（hashKey）同理，也必须是纯字符串，保证字段名清晰可读。

> 补充：我们常用的 `StringRedisTemplate`，本质就是一个 key 和 value 默认都用 String 序列化的 RedisTemplate，它的 key 天然就是可读的。但它只能存字符串，存对象需要自己手动转 JSON，便利性不足。

------

### 三、将 value 改成使用 JSON 序列化器

对应配置里的这两行：

```
redisTemplate.setValueSerializer(jsonRedisSerializer);
redisTemplate.setHashValueSerializer(jsonRedisSerializer);
```

我们选择 `GenericJackson2JsonRedisSerializer` 这类 JSON 序列化器，完美解决了默认 JDK 序列化的所有问题：

1. **明文可读** value 会以标准 JSON 格式存入 Redis，在任何客户端里都能直接看到对象的字段和值，排查问题一目了然。
2. **跨语言通用** JSON 是业界通用数据格式，Java、Python、Go、前端都能正常解析，微服务多语言架构下没有任何兼容障碍。
3. **体积更紧凑** 相比 JDK 序列化，JSON 体积更小，更节省 Redis 宝贵的内存资源。
4. **使用依然便捷** 业务代码不用手动做 JSON 转换，直接传入 Java 对象，序列化器会自动完成对象→JSON 的转换；读取时也会自动反序列化为 Java 对象，开发体验和默认方案一样方便。

> 补充说明：`GenericJackson2JsonRedisSerializer` 会在 JSON 里自动带上类名信息，反序列化时能自动还原成原本的 Java 类型，不用我们手动指定目标类，非常适合泛型为 `Object` 的通用 RedisTemplate。

------

### 四、完整配置的设计逻辑

结合第三张图的配置代码，标准生产配置遵循一个原则：**所有「键」用字符串，所有「值」用 JSON**。

| 配置项              | 序列化器                           | 设计目的                              |
| ------------------- | ---------------------------------- | ------------------------------------- |
| keySerializer       | StringRedisSerializer              | 保证 Redis 主键可读、可运维           |
| hashKeySerializer   | StringRedisSerializer              | 保证 Hash 的字段名可读                |
| valueSerializer     | GenericJackson2JsonRedisSerializer | 对象自动转 JSON，可读、跨语言、省内存 |
| hashValueSerializer | GenericJackson2JsonRedisSerializer | Hash 的字段值同样采用 JSON 序列化     |

![](G:\Redis实战\assets\自定义RestTemplate序列化器的代码实现.png)

不要忘记还要引入对应的依赖：

```xml
<dependencies>
    <!--    redis    -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-redis</artifactId>
    </dependency>
    <!--    连接池依赖    -->
    <dependency>
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-pool2</artifactId>
    </dependency>

    <!--    Json序列化器依赖(Jackson),GenericJackson2JsonRedisSerializer需要    -->
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
    </dependency>
</dependencies>
```

```java
@Configuration
public class RestTemplateConfig {

    @Bean
    public RedisTemplate<String,Object> redisTemplate(RedisConnectionFactory redisConnectionFactory){
        //创建RestTemplate
        RedisTemplate<String,Object> redisTemplate = new RedisTemplate<>();
        
        //设置连接工厂
        redisTemplate.setConnectionFactory(redisConnectionFactory);
        
        //设置序列化工具
        GenericJackson2JsonRedisSerializer jsonRedisSerializer = new GenericJackson2JsonRedisSerializer();
        
        //将字符串类型的key在序列化时使用String序列化器
        redisTemplate.setHashKeySerializer(RedisSerializer.string());
        redisTemplate.setKeySerializer(RedisSerializer.string());
        
        //将value和hashValue在序列化时使用Json序列化器
        redisTemplate.setValueSerializer(jsonRedisSerializer);
        redisTemplate.setHashValueSerializer(jsonRedisSerializer);
        return redisTemplate;
    }


}
```

------

# 下面是一些特殊情况：

前言：在上面我们说到将`value`以及`hashValue`的序列化器从原来的使用原生JDK的序列化器`ObjectOutPut`改为使用`Json`序列化器，这种方式虽说增强了**可读性**，但是在写出的`value`是一个对象时，会同时把该对象的**字节码信息**也给一并写出，像这样的对象越来越多时会**给内存造成很大的开销**，因此`value`和`hashValue`在序列化时我们不再让其使用`Json`序列化器，而是采用`String`字符串序列化器。先将对象转为`Json`格式的字符串然后再序列化，反序列化则是拿到`Json`格式的字符串，再转为对应的对象。

![](G:\Redis实战\assets\使用Json序列化器存在的问题.png)

![](G:\Redis实战\assets\手动将value序列化到反序列化的过程.png)

既然`value`以及`hashValue`要改为使用`String`序列化器，那么一般情况来说我们是要对配置类中`RestTemplate`设置序列化器的部分进行修改的，**但是**，在`Spring Data Redis`中已经为我们提供了一个`key`和`value`都是采用`String`序列化器的这么一个类，它就是`StringRestTemplate`。

注意，当`value`设置为`String`序列化器时，那么在`value`位置传参只能传递`string`字符串，不能传递其它的类型。

![](G:\Redis实战\assets\StringRestTemplate.png)

注意：无论是将对象转为`Json`格式的字符串，还是反序列化时将`Json`格式的字符串转为对象时，建议使用`hutool`包中的`JSONUtil`工具类，**不需要**参照`ppt`上面的这种**过时写法**。

