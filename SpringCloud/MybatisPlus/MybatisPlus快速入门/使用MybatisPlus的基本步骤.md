![](G:\SpringCloud\assets\使用MybatisPlus的基本步骤.png)

# MyBatis-Plus 讲解

## 一、什么是 MyBatis-Plus

MyBatis-Plus（简称 MP）是 **MyBatis 的增强工具包**，**只做增强，不修改 MyBatis 本身**，完全兼容原生 MyBatis。 就像 PPT 里写的两个核心特点：

1. **润物无声**：引入 MP 不会破坏原有 MyBatis 项目的代码，原有 XML、自定义 SQL 全部可以继续使用，无缝接入。
2. **效率至上**：简单配置后，单表的增删改查（CRUD）不用手写 SQL，节省大量重复代码的开发时间MyBatis-Pl...。

PPT 上展示的 SpringBoot 使用 MP 的核心步骤：

1. 引入`mybatis-plus-boot-starter`依赖，**替换掉原来的 mybatis 启动依赖**

```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-boot-starter</artifactId>
    <version>3.5.3.1</version>
</dependency>
```

1. 自定义 Mapper 接口，继承 MP 提供的`BaseMapper<实体类>`，接口内部**不需要写任何方法**，就自带了`insert、deleteById、selectById、updateById`等全套单表 CRUD 方法。

```java
public interface UserMapper extends BaseMapper<User> {
}
```

> 补充：还需要在启动类加上`@MapperScan("mapper包路径")`，告诉 Spring 扫描 mapper 接口。

除此之外 MP 还自带很多实用能力：

- 条件构造器`QueryWrapper / LambdaQueryWrapper`，链式拼接查询条件
- 自动分页插件、逻辑删除、字段自动填充（创建时间 / 更新时间）
- 代码生成器，一键生成 Entity、Mapper、Service、Controller 全套代码