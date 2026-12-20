![](G:\JavaWeb\asset\rollbackFor.png)

# rollbackFor 属性讲解

`rollbackFor` 是 `@Transactional` 的属性，**用来指定：当抛出哪些异常类型时，执行事务回滚**。

## Spring 事务默认规则（重点，面试高频考点）

> 默认情况下，Spring 事务**只有遇到 `RuntimeException`（运行时异常）或者 `Error` 错误，才会回滚事务**。
>
> 如果抛出**受检异常（编译异常，直接继承 Exception，不继承 RuntimeException）**，**默认不会回滚事务**！

Java 异常分为两大类：

1. **运行时异常 RuntimeException**：空指针、算数异常`1/0`，代码不需要声明`throws`。Spring 默认遇到它就回滚。
2. **受检异常（编译异常）**：例如`IOException`，必须在方法上写`throws`声明抛出。**默认 Spring 看见这类异常，不会回滚，已经执行成功 SQL 会直接提交数据库，产生脏数据。**

### 反面示例（不加 rollbackFor 的坑）

```java
@Transactional
public void save(Emp emp) throws IOException {
    empMapper.insert(emp); //插入员工
    throw new IOException("读取文件失败"); //抛出受检异常
}
```

这里抛出`IOException`，属于受检异常。👉 **事务不会回滚！员工数据会保存到数据库，出现业务逻辑错误。**



## rollbackFor = {Exception.class} 作用

```java
@Transactional(rollbackFor = {Exception.class})
```

代表：**只要抛出`Exception`以及它所有子类的全部异常，不管是运行时异常，还是受检异常，一律触发事务回滚**。这是企业开发最常用写法，避免受检异常造成事务不回滚的坑。

### 其他写法

1. 指定单个异常：

   ```java
   @Transactional(rollbackFor = IOException.class)
   ```

   只有抛出 IOException 才回滚。

   

2. 指定多种异常：

   ```java
   @Transactional(rollbackFor = {IOException.class, SQLException.class})
   ```

------



## 配套了解：noRollbackFor

和`rollbackFor`相反：**就算抛出该异常，也不要回滚事务**。

```java
@Transactional(noRollbackFor = {NullPointerException.class})
```

含义：就算出现空指针异常，事务仍然提交，不回滚。

## ⚠️超级重要坑点

**如果你在方法内部 `try‑catch` 把异常捕获吃掉，不向外抛出，那么无论`rollbackFor`怎么配置，事务都不会回滚！**

> Spring 事务是**检测方法向外抛出的异常对象**。异常被你 catch 住不抛出去，Spring 完全感知不到发生错误。

错误示范：

```java
@Transactional(rollbackFor = Exception.class)
public void save(Emp emp){
    try {
        empMapper.insert(emp);
        throw new IOException("出错");
    }catch (IOException e){
        e.printStackTrace();
        //异常被吞掉，没有往外抛！事务不会回滚！
    }
}
```

如果捕获异常之后还想要回滚，两种方案：

1. catch 之后，把异常重新`throw`抛出去。
2. 在 catch 手动获取事务管理器，设置回滚。

## 简单总结

1. 不加`rollbackFor`：只回滚运行时异常`RuntimeException`、`Error`；受检异常不回滚。
2. `rollbackFor={Exception.class}`：所有异常全部回滚，项目中最常用。
3. 异常被`try‑catch`吞掉不抛出，事务注解完全失效。