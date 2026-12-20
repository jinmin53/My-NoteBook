![](G:\JavaWeb\asset\自动配置-（@Conditional）.png)

# @Conditional 及其衍生注解讲解

`@Conditional` 是 Spring 原生的**条件注解（父注解）**，SpringBoot 基于它衍生出一大批方便使用的条件注解。

**核心作用：只有满足指定条件，才会把 Bean 注册进 IOC 容器；条件不满足，则完全不创建这个 Bean。**

可以标注在两个位置：

1. **@Bean 方法上**：只控制当前这一个 Bean。条件不成立，这个 @Bean 方法直接不执行。
2. **@Configuration 配置类上**：控制类里面**所有的 @Bean 方法**。条件不成立，整个配置类全部失效，里面所有 Bean 都不会创建。

------

## SpringBoot 常用衍生注解

### 1. @ConditionalOnClass

> 判断：当前项目的类路径中**是否存在指定 class 字节码文件（对应 jar 包是否被引入）**。
>
> 使用场景：**引入对应第三方依赖，才创建 Bean；没有导入 jar 包，直接不生成 Bean**。

示例：

```java
@Configuration
//只有引入Gson的jar包，Gson.class存在，这个配置类才生效
@ConditionalOnClass(com.google.gson.Gson.class)
public class GsonAutoConfiguration {
    @Bean
    @ConditionalOnMissingBean
    public Gson gson(){
        return new Gson();
    }
}
```

如果 pom 没有引入 gson 依赖，`Gson.class`找不到，条件不成立，整个配置类全部作废。

### 2. @ConditionalOnMissingBean

> 判断：IOC 容器**不存在该类型的 Bean，才去创建当前 Bean**。
>
> 如果开发者自己已经注册了同类型 Bean，条件不成立，该 @Bean 方法不会执行。

```java
@Bean
@ConditionalOnMissingBean
public Gson gson(){
    return new Gson();
}
```

### 3. @ConditionalOnProperty

> 判断：读取配置文件（application.yml/properties），判断配置项是否存在、值是否匹配。
>
> 可以用配置文件开关来控制 Bean 是否创建。

```java
@Bean
//配置文件 my.test.enable=true 的时候，才创建这个Bean
@ConditionalOnProperty(prefix="my.test", name="enable", havingValue="true")
public MyDemoBean myDemoBean(){
    return new MyDemoBean();
}
```

配置文件没有写这个配置，或者值不为 true，Bean 不会创建。



## 标注位置的区别

1. **写在 @Bean 方法上**

   只对这一个 Bean 生效，配置类中其他 @Bean 不受影响。

```java
@Configuration
public class DemoConfig{
    @Bean
    @ConditionalOnMissingBean
    public Gson gson(){...}

    @Bean
    public GsonBuilder builder(){...} //不受上面条件控制，总会创建
}
```

2. **写在 @Configuration 配置类上**

   对类里面全部 @Bean 生效，条件不满足，类中所有 Bean 全部放弃创建。

```java
@Configuration
@ConditionalOnClass(Gson.class) //类上加条件
public class DemoConfig{
    //下面两个Bean全部受类上条件约束
    @Bean
    public Gson gson(){...}
    @Bean
    public GsonBuilder builder(){...}
}
```

> 底层关键点：`@ConditionalOnClass`条件判断发生在 Bean 创建**之前**。条件不满足，方法直接跳过，**Bean 根本不会实例化，不是创建完Bean之后再删除**。

![](G:\JavaWeb\asset\自动配置（@Conditional）小结.png)