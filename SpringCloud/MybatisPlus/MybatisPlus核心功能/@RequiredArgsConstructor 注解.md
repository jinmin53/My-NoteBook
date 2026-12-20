# @RequiredArgsConstructor

这个注解来自 **Lombok**。

## 作用

自动生成**包含所有 `final` 修饰成员变量**的构造方法。

```java
private final IUserService userService;
```

`userService` 加了 `final`，Lombok 就自动生成构造器：

```java
public UserController(IUserService userService) {
    this.userService = userService;
}
```

## 和 Spring 注入的关系

SpringBoot 推荐**构造器注入**，代替`@Autowired`。 有这个自动生成的构造函数，Spring 会自动把`userService`注入进来，**不需要写 @Autowired**。

## 区分几个 Lombok 构造注解

1. `@NoArgsConstructor`：无参构造
2. `@AllArgsConstructor`：全参构造（所有字段）
3. `@RequiredArgsConstructor`：只对 `final` / `@NonNull` 的字段生成构造方法