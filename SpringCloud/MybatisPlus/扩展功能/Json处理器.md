![](G:\SpringCloud\assets\Json处理器.png)

核心作用：实现数据库`Json`数据类型的字段信息和`Java`实体类的互相转换。

# JSON 处理器（MyBatisPlus JacksonTypeHandler）

## 核心作用

数据库有`JSON`类型字段（本例是`info`），数据库底层存 JSON 字符串。 通过`JacksonTypeHandler`，实现自动转换：

- **写库**：Java 对象 → 自动序列化为 JSON 字符串存入数据库
- **读库**：数据库取出 JSON 字符串 → 自动反序列化成 Java 实体对象（UserInfo）

## 代码逐段拆解

### 1. 内部实体 UserInfo

用来封装 JSON 里面的属性：age、intro、gender

```java
@Data
public class UserInfo {
    private Integer age;
    private String intro;
    private String gender;
}
```

对应数据库 info 字段里的 JSON 内容：

```json
{"age":20,"intro":"佛系青年","gender":"male"}
```

### 2. User 主实体类

```java
@Data
@TableName(value="user", autoResultMap = true)
public class User {
    private Long id;
    private String username;

    // 指定这个字段使用JacksonTypeHandler处理器
    @TableField(typeHandler = JacksonTypeHandler.class)
    private UserInfo info;
}
```

两个关键点：

1. `@TableField(typeHandler = JacksonTypeHandler.class)` 标记当前`info`字段启用 JSON 类型处理器，告诉 MyBatis 用 Jackson 做序列化 / 反序列化。
2. `@TableName(autoResultMap = true)` 必须开启！作用：自动生成结果映射，否则查询的时候，类型处理器不会生效，无法把数据库 JSON 转为 UserInfo 对象。

## 完整转换流程

1. 查询：数据库取出`{"age":20,"intro":"佛系青年","gender":"male"}`字符串
2. JacksonTypeHandler 捕获这个字符串，使用 Jackson 反序列，生成`UserInfo`对象
3. 新增 / 更新：`user.setInfo(userInfoObject)`传入 UserInfo 对象
4. JacksonTypeHandler 把对象序列化成 JSON 字符串，存入数据库 JSON 字段

## 依赖

`JacksonTypeHandler`是 MP 自带的，但是需要项目引入 jackson 相关依赖（springboot-web 自带）。