![第三方bean的管理](G:\JavaWeb\asset\第三方bean的管理.png)

# 第三方 Bean 与 @Bean 注解

## 核心背景

`@Component、@Service、@Controller`这类注解，**需要写在类的源码上**。

如果是第三方依赖中的类（阿里云 OSS、MyBatis、Redis 等 SDK 提供的类），我们拿不到源码，不能修改源码添加 @Component，此时就使用 **`@Bean`注解**，手动创建对象交给 IOC 容器管理。

## @Bean 作用

`@Bean`写在普通方法上：**把该方法返回的对象，交给 Spring IOC 容器，作为 Bean 存入容器**。

### 两种书写位置

1. **写在 SpringBoot 启动类（不推荐）**

```java
@SpringBootApplication
public class SpringbootWebConfigApplication {
    @Bean
    public AliyunOSSOperator aliyunOSSOperator(AliyunOSSOperatorProperties ossProperties){
        return new AliyunOSSOperator(ossProperties);
    }
}
```

> 缺点：启动类本职是启动项目，如果大量 @Bean 写在这里，代码杂乱，职责混乱。
>
> 注意：我们能在启动类上手动声明@Bean注解来创建对象，是因为启动类的注解@SpringBootApplication本身底层也是封装了@Configuration。

1. 写在配置类（推荐）

   自定义配置类，类上加`@Configuration`注解，专门存放第三方 Bean 的定义，集中管理配置。

```java
@Configuration
public class OSSConfig {
    @Bean
    public AliyunOSSOperator aliyunOSSOperator(AliyunOSSOperatorProperties ossProperties){
        return new AliyunOSSOperator(ossProperties);
    }
}
```

## 两个重要注意事项

1. **方法参数自动装配**

   `@Bean`修饰的方法，如果有形参，Spring 容器会自动从 IOC 容器中寻找对应类型的 Bean，自动注入，**不需要写 @Autowired**。

   例子中`AliyunOSSOperatorProperties ossProperties`，容器自动把这个 bean 传入方法。

   

2. **Bean 的名称**

- 默认 Bean 名称 = **方法名**，上面例子 bean 名字就是`aliyunOSSOperator`
- 手动指定名称：`@Bean(name = "ossOperator")`

## @Component 和 @Bean 的区分（面试题）

1. **@Component（@Service/@Controller/@Repository）**

   作用在**类上面**。

   适用：**项目自己编写的类**，我们可以修改源码，直接在类上加注解。

   

2. **@Bean**

   作用在**方法上面**。

   适用：**第三方 jar 包里面的类**，我们无法修改源码，手动 new 对象，通过方法返回交给 IOC 容器。

   

### 简单记忆

> 自己写的类：`@Component`；别人写的类（第三方依赖）：`@Bean`。

![](G:\JavaWeb\asset\第三方bean的管理小结.png)