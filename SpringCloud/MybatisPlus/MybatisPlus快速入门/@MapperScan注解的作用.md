**我们先来看一段启动类的代码：**

```java
package com.itheima.mp;

import org.mybatis.spring.annotation.MapperScan;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@MapperScan("com.itheima.mp.mapper") //重点
@SpringBootApplication
public class MpDemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(MpDemoApplication.class, args);
    }

}


```

## `@MapperScan("com.itheima.mp.mapper")` 功能解释

这是 **MyBatis-Plus** 框架提供的一个注解，作用非常核心，下面从几个维度来解释：

------

### 1. 核心功能：批量扫描 Mapper 接口

`@MapperScan` 告诉 Spring 容器：**请扫描 `com.itheima.mp.mapper` 这个包（及其子包）下的所有接口，把它们注册为 MyBatis 的 Mapper Bean，就不用在每个mapper类上加上@Mapper注解。**

结合你项目中的实际文件来看，就是把：

```
com.itheima.mp.mapper.UserMapper   → 注册为 Spring Bean
```

------

### 2. 为什么需要它？

在 MyBatis 中，Mapper 是 **接口**，不是实现类。MyBatis 会在运行时通过 **动态代理** 自动生成接口的实现类。但 Spring 容器需要知道哪些接口需要被代理，有两种方式：

| 方式                                    | 说明                                                         |
| :-------------------------------------- | :----------------------------------------------------------- |
| **`@MapperScan`**（当前项目使用的方式） | 一次性扫描整个包，**推荐**。新增 Mapper 接口时无需额外配置。 |
| **每个 Mapper 接口上加 `@Mapper`**      | 逐个标记，麻烦且容易遗漏。                                   |