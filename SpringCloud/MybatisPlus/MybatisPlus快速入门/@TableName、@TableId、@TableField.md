![](G:\SpringCloud\assets\MybatisPlus中的三个常见注解.png)

![](G:\SpringCloud\assets\MybatisPlus中的三个常见注解小结.png)

# MyBatisPlus 三大注解讲解

核心一句话：**这三个注解用来告诉 MP，实体类和数据库表、字段之间怎么映射**，当默认规则不满足的时候，就用注解手动指定。

> MP 默认映射规则（先记住，方便理解什么时候要用注解）
>
> 1. 类名驼峰转下划线作为表名：`UserInfo` → `user_info`
> 2. 实体类属性名驼峰转下划线作为字段名：`userName` → `user_name`
> 3. 默认把名字叫`id`的属性当成主键。 只要不符合上面规则，就需要注解。

## 1. @TableName

作用：**指定当前实体类对应的数据库表名**。 使用场景：类名和数据库表名不一致。 示例：

```java
// 实体类叫User，但是数据库表叫 tb_user
@TableName("tb_user")
public class User {
}
```

不加这个注解的话，MP 会默认去查`user`表，就会报错找不到表。

## 2. @TableId

作用：标记**主键字段**，并且指定主键的生成策略。 属性：

- `value`：数据库主键字段名，属性名和数据库主键名不一致时填写
- `type`：主键类型（IdType 枚举）
  - `AUTO`：数据库自增（数据库设置了 auto_increment，由数据库负责生成 id）
  - `INPUT`：手动输入 id，插入前代码自己给 id 赋值
  - `ASSIGN_ID`：MP 自动生成雪花算法 ID（默认，适合分布式、不依赖数据库自增）

示例：

```java
@TableId(value="id", type= IdType.AUTO)
private Long id;
```

## 3. @TableField

作用：标记**普通字段**，配置实体属性和数据库字段的映射。

### 常用属性

- `value`：指定数据库字段名
- `exist = false`：代表这个**实体属性在数据库中没有对应的字段**，MP 在生成 SQL 的时候忽略这个属性

### 4 个典型使用场景（PPT 里的）

1. **成员变量名和数据库字段名不一致**

```java
// 实体属性name，数据库字段是 username
@TableField("username")
private String name;
```

------

2. **布尔类型变量以 is 开头** Java 布尔属性`isMarried`，默认 getter 是`isMarried()`，MP 解析会出错，需要手动映射到`is_married`。

```java
@TableField("is_married")
private Boolean isMarried;
```

------

3. **变量名和数据库关键字冲突** 比如数据库有`order`关键字，不能直接用，需要映射。

```java
@TableField("`order`")
private Integer order;
```

> 反引号```是 mysql 的转义，告诉数据库这是字段名，不是关键字。

------

4. **成员变量不是数据库字段**（实体里额外加的业务字段，表里面没有）

```java
@TableField(exist = false)
private String address;
```

> MP 生成 insert、select 等 SQL 的时候，会跳过 address，不会去数据库找 address 字段。