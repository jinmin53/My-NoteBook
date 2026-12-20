![](G:\SpringCloud\assets\全局枚举处理器的yml配置.png)

![](G:\SpringCloud\assets\@EnumValue注解的作用.png)

`@EnumValue`是 MyBatisPlus 注解，标注枚举中需要存入数据库的属性；配合全局枚举处理器`MybatisEnumTypeHandler`，实现数据库数字和 Java 枚举自动双向转换。

# @EnumValue 注解详解（MyBatisPlus）

## 作用

`@EnumValue` 标记**枚举里哪个成员变量的值，是要存入数据库的值**。 MP 的 `MybatisEnumTypeHandler` 会识别这个注解：

- 写库：把被`@EnumValue`修饰的`int value`存进数据库（存入数字 1 或 2）
- 读库：数据库读到数字 1，自动转成枚举对象`UserStatus.NORMAL`

## 结合你这段代码

```java
@Getter
public enum UserStatus {
    NORMAL(1, "正常"),
    FREEZE(2, "冻结");

    @EnumValue
    private final int value;
    @JsonValue
    private final String desc;

    UserStatus(int value, String desc) {
        this.value = value;
        this.desc = desc;
    }
}
```

`@EnumValue`打在`value`字段上，代表：数据库存储的就是`value`的值。 `desc`只是描述文本，**不会存入数据库**。

## 配套全局配置（第一张图 yaml）

```yml
mybatis-plus:
  configuration:
    default-enum-type-handler: com.baomidou.mybatisplus.core.handlers.MybatisEnumTypeHandler
```

这行配置就是**开启全局枚举处理器**，让 MP 自动扫描枚举类里的`@EnumValue`注解，完成数据库数字 ↔ Java 枚举对象的互相转换。



## 完整转换流程

1. 插入：`user.setStatus(UserStatus.NORMAL)` → MP 读取`@EnumValue`标记的 value=1 → 数据库存入数字`1`
2. 查询：数据库读到数字`1` → MP 自动匹配到`UserStatus.NORMAL` → 实体类 status 属性得到枚举对象

## 关键注意点

1. **一个枚举里面只能有一个字段加`@EnumValue`**，不能多个字段同时标记。
2. 如果不配置全局`MybatisEnumTypeHandler`，`@EnumValue`不会生效，MP 不会自动转换。
3. 对比：`@EnumValue`是 MP 提供的注解，用来标记**存数据库的值**；不是 Spring 注解。
4. `@EnumValue` 只管 **MyBatis 和数据库之间的转换**（数据库存数字）；**不管返回前端的 JSON 序列化**，要想自定义将枚举中的成员变量进行返回，可以使用`@JsonValue`注解。