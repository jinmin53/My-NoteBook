![](G:\SpringCloud\assets\IService批量插入性能对比.png)

# MyBatisPlus IService 批量插入性能对比笔记

## 核心原理

数据库插入最大的开销，**不是 SQL 语句执行本身，而是网络往返 + 事务提交**。每一次和数据库建立请求交互，都会消耗大量时间。

### 1. 普通 for 循环逐条插入（最差）

```java
for(User user : userList){
    userMapper.insert(user);
}
```

- 循环里每调用一次`insert`，就**单独发送一条 insert SQL 给数据库**
- 10 万条数据 = 10 万次网络请求、10 次事务提交（默认自动提交事务）
- 每次都要：建立通信 → 数据库解析 SQL → 写入磁盘 → 返回结果
- 大量网络 IO，速度极慢，**绝对不推荐**

> 注意：就算外层加事务，减少了事务提交开销，但依然是 10 万次网络往返，只是稍微快一点。

### 2. IService.saveBatch (集合) MP 自带批量插入（中等性能）

```java
userService.saveBatch(userList);
```

MP 的`saveBatch`方法底层逻辑：

1. 默认**每 1000 条分一次批**（可以设置 batchSize）
2. 每一批生成多条`INSERT`，用同一个`PreparedStatement`预编译对象，**addBatch 攒 SQL**，最后一次性`executeBatch()`提交
3. 一批只做**1 次网络请求**，大大减少网络交互次数
4. 但是：**MySQL 驱动默认不会把多条 SQL 合并成一条 SQL**，底层还是多条独立 insert，只是一次网络包发送

👉 优点：大幅减少网络次数，性能远高于 for 循环单条插入 👉 缺点：驱动默认不重写 SQL，数据库还是依次执行多条 insert 语句

### 3. 开启 rewriteBatchedStatements=true（性能最优）

这个参数写在**JDBC 连接串**（`properties`文件的书写方式）：

```properties
spring.datasource.url=jdbc:mysql://127.0.0.1:3306/mp_db?rewriteBatchedStatements=true
```

yml 配置方式：

```yml
spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:3306/你的数据库名?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai&rewriteBatchedStatements=true
    username: root
    password: 123456
    driver-class-name: com.mysql.cj.jdbc.Driver
```

> 重点：`rewriteBatchedStatements=true` 追加在 url 末尾，多个参数用`&`分隔。

#### 作用：

MySQL JDBC 驱动的开关。开启之后，驱动会**拦截批量提交的多条 insert，自动重写 SQL**。 多条独立的

```mysql
insert into user(...) values (a1,b1);
insert into user(...) values (a2,b2);
```

合并成**一条多值 INSERT 语句**：

```mysql
insert into user(...) values (a1,b1),(a2,b2);
```

数据库**只需要解析一次 SQL，一次性写入多行**，数据库层面开销降到最低。

> ⚠️ 重点：**必须配合 saveBatch 使用**，单独开这个参数没用；只对 MySQL 有效，其他数据库不支持这个参数。

## 三者性能排序（从慢到快）

普通 for 单条插入 ＜ saveBatch 默认（未开 rewriteBatchedStatements） ＜ saveBatch + rewriteBatchedStatements=true

## 关键面试要点

1. `saveBatch`并不是自动合并 SQL，**合并 SQL 是 MySQL 驱动的能力，不是 MyBatisPlus 能力**。
2. rewriteBatchedStatements 只对 MySQL 生效，Oracle、PostgreSQL 没有这个参数。
3. 并不是 batchSize 越大越好，一次性几万条会导致数据包过大、内存溢出，一般设置 1000~2000。
4. 大批量插入（百万级），就算开启批量插入，也建议分多次分批，防止事务日志爆掉。

## 一句话总结

性能差距根源是**网络交互次数**；开启`rewriteBatchedStatements=true`之后，MySQL 驱动把多条 insert 合并成一条多值 insert，数据库只解析一次 SQL，所以速度最快。



# batchSize 设置笔记

##  设置位置：**方法第二个参数，代码层面设置，没有 yml 全局配置**

IService 的`saveBatch`是重载方法：

```java
// 重载1：不传batchSize，默认 1000
userService.saveBatch(userList);

// 重载2：第二个参数自定义batchSize
userService.saveBatch(userList, 500);
```

- 默认常量：`DEFAULT_BATCH_SIZE = 1000`
- 含义：**每攒够 batchSize 条，就执行一次 executeBatch，刷入数据库**
- 同规则：`saveOrUpdateBatch、updateBatchById`也支持第二个参数设置 batchSize

❗重点：MP**没有在 application.yml 提供全局配置 batchSize 的选项**，只能每次调用方法传参控制。

