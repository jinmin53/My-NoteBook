![](G:\JavaWeb\asset\@Transactional事务管理注解.png)

## SpringBoot @Transactional 注解

原生 MySQL 事务，需要我们手写 SQL 去开启、提交、回滚事务。在 Java 业务开发中不会手写这些底层 SQL。Spring 提供`@Transactional`注解，把事务交给 Spring 框架自动管理。

**注解作用**：被该注解标记后，Spring 自动完成事务流程：

方法执行前 → 自动开启事务；

方法正常执行完毕无异常 → 自动执行 commit 提交；

方法抛出异常 → 自动执行 rollback 回滚事务。

### 写在不同位置的效果

1. **写在方法上（开发推荐）**

   仅对**当前 public 方法**生效。只有调用这个被标记的方法，才会开启事务；类里面其他方法不受事务影响。示例中就加在新增员工`save`方法上，只给新增员工逻辑施加事务保护。

   

2. **写在类上**

   当前类中**所有 public 方法全部生效**。类中每一个 public 方法运行都会自动开启事务。适合类里面绝大多数业务方法都需要事务的场景。

   

3. **写在接口上**

   实现这个接口的**实现类中 public 方法都会生效**。但是存在坑：如果项目使用 CGLIB 代理（类代理，没有实现接口），写在接口上的`@Transactional`会直接失效。**开发不推荐写在接口上**。

   

### yml 日志配置

```yaml
logging:
  level:
    org.springframework.jdbc.support.JdbcTransactionManager: debug
```

把 Spring 事务管理器的日志输出级别设置为`debug`。👉 **只有`JdbcTransactionManager`这个类产生的 debug 日志可以输出到控制台；项目其余所有类依旧遵守全局日志输出级别 info，其他无关debug 日志不会打印。**

运行项目时，控制台会打印事务底层完整日志，可以直观看到：什么时候开启事务、什么时候提交事务、什么条件触发回滚。用来调试、排查事务失效问题。

示例代码中 `int i = 1/0;` 模拟运行时异常，触发事务回滚，前面插入员工的 SQL 也会撤销，不会存入数据库。

