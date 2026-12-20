## MyBatis-Plus 和 MyBatis 的区别

1. **定位关系** MyBatis 是原生持久层框架，负责 Java 对象和数据库 SQL 映射； MP**不是替代 MyBatis，是 MyBatis 的增强插件**，底层依旧依赖 MyBatis，原生 MyBatis 的所有功能（XML 写 SQL、注解 SQL）MP 都保留支持。
2. **基础 CRUD 开发方式**

- MyBatis：每一个增删改查，都要手动在 XML 或者注解里写对应的 SQL 语句。哪怕最简单的根据 id 查询，也要手写`<select>`标签。
- MyBatis-Plus：单表基础 CRUD 不用写 SQL。继承`BaseMapper`直接调用现成方法；复杂多表查询，依旧可以像原生 MyBatis 一样写 XML 自定义 SQL。

3. **开发效率**

- MyBatis：灵活，但是大量重复单表 SQL，代码量大，重复劳动多。
- MyBatis-Plus：单表开发效率极高，减少重复工作量；复杂查询场景下，回落至原生 MyBatis 写法。

4. **额外内置功能** MyBatis 只有基础的 **ORM 映射能力**，分页、逻辑删除等功能需要自己手写； MP 内置分页插件、逻辑删除、主键策略、自动填充、代码生成器等开箱即用功能。



### 补充知识点：

# ORM

ORM 全称：**Object Relational Mapping，对象关系映射**。

## 核心含义

数据库是**关系型数据库**，用**表、行、列**存储数据；Java 代码里是**对象（类、实例）**。 ORM 就是一套**自动把 Java 对象 ↔ 数据库表记录互相转换**的机制。

- 数据库：`user`表，字段`id,name,age`
- Java：`User`类，属性`id,name,age`

> 当你操作 Java 对象时，ORM 框架自动帮你转换成 SQL 去操作数据库；查询拿到数据库记录时，自动把查询结果封装成 Java 对象，**不用手动写代码把 ResultSet 的数据一个个 set 进对象**。

## MyBatis 和 MyBatis-Plus 在 ORM 上的区别

1. **MyBatis：半自动 ORM 框架** 它完成了结果集到 Java 对象的映射（查询出来自动封装实体类），**但是 SQL 语句仍然需要你自己手写**。 你要自己写`select * from user where id=?`，MyBatis 只负责执行 SQL 并把返回行转成 User 对象。
2. **MyBatis-Plus：基于 MyBatis 进一步增强 ORM 能力** 除了拥有 MyBatis 的对象映射能力，还能**根据实体类自动生成基础 CRUD 的 SQL**。 你只需要定义好`User`实体类，MP 会自动识别实体类属性和数据库表字段的对应关系，直接生成`insert`、`selectById`等 SQL，不用手写。

## 举个直观例子

实体类：

```java
public class User{
    private Long id;
    private String name;
}
```

数据库 user 表：id、name

ORM 做的事：

- 代码 `userMapper.selectById(1L)` → 框架自动生成`select id,name from user where id = 1`，执行后，把查到的一行记录自动封装成`User`对象返回给你。

## 对比全 ORM 框架（比如 Hibernate）

Hibernate 是**全自动 ORM**：几乎完全不用写 SQL，全部靠对象操作；缺点是 SQL 不好控制，复杂场景性能不好调优。 MyBatis 半自动，SQL 可控；MP 是在 MyBatis 基础上，**单表场景自动生成 SQL，复杂场景依旧可以手写 SQL**，兼顾效率和灵活性。

一句话总结：

> ORM 就是**对象 ↔ 数据库记录自动转换**的技术，目的就是减少手动把数据库数据转为 Java 对象的样板代码。