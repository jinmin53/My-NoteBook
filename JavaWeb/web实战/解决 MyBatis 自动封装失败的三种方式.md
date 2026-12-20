![](G:\JavaWeb\asset\MyBatis 自动封装失败的原因.png)



场景前提：

数据库字段：`create_time`、`update_time`（下划线命名）

实体属性：`createTime`、`updateTime`（驼峰命名）

名称不一致，MyBatis 默认无法自动封装，下面三种方案逐一讲解。

## 方式 1：手动结果映射 @Results + @Result（注解方式）

```java
@Results({
    @Result(column = "create_time", property = "createTime"),
    @Result(column = "update_time", property = "updateTime")
})
@Select("select id, name, create_time, update_time from dept order by update_time desc")
List<Dept> findAll();
```

- `column`：数据库查询出来的字段名

- `property`：实体类里面的属性名

  ✅优点：直观，精准控制映射关系

  ❌缺点：复用性很差，每一个查询方法都需要重复写这套注解；项目中很少首选。

  

## 方式 2：SQL 查询起别名

```java
@Select("select id, name, create_time createTime, update_time updateTime from dept")
List<Dept> findAll();
```

原理：执行 SQL 时，把数据库 `create_time` 起别名 `createTime`。

查询返回的列名就变成 `createTime`，和实体属性名完全一致，MyBatis 自动封装。

✅优点：不需要额外配置

❌缺点：每条 SQL 都要手动写别名，SQL 语句变得冗长，维护麻烦。



## 方式 3：开启驼峰自动命名转换【推荐】

在配置文件开启：

yml 写法：

```yaml
mybatis:
  configuration:
    map-underscore-to-camel-case: true
```

properties 写法：

```properties
mybatis.configuration.map-underscore-to-camel-case=true
```

### 原理

开启后 MyBatis 内置自动转换规则：

**下划线命名数据库字段 ↔ 驼峰命名 Java 属性**

```
create_time` ➡ `createTime
update_time` ➡ `updateTime
```

✅优点：**全局生效，一次配置，所有实体自动映射**，不需要改 SQL、不需要加注解，开发最省事。

❌局限：只能处理「下划线 ↔ 驼峰」这种标准格式；**如果字段和属性命名差异很大**（如 db 字段`ct`，实体`createTime`），这个配置就失效，只能用另外两种方案。



![](G:\JavaWeb\asset\解决 MyBatis 自动封装失败的三种方式.png)