# 课堂精讲：DDL/DQL/DML 对应 Java JDBC 执行方法（全网最细）

同学们，坐好！今天我们**把 SQL 三大分类和 Java 执行方法一一绑定**，彻底搞懂：**写什么 SQL，就用什么 Java 方法**，以后写代码绝对不混淆、不报错！

先回顾**三大 SQL 分类**（必背）：

1. **DML**：数据操作语言 → 增 (insert)、删 (delete)、改 (update)
2. **DQL**：数据查询语言 → 查询 (select)
3. **DDL**：数据定义语言 → 建表、删表、改表 (create/alter/drop)

------

## 核心总规则

1. **DML（增删改） + DDL（库表操作）** → 统一用：`executeUpdate()`
2. **DQL（查询）** → **只能用**：`executeQuery()`
3. 通用方法（极少用）：`execute()` → 所有 SQL 都能执行

------

# 一、DML 语句（增删改）→ 执行方法：`executeUpdate()`

### 1. 适用 SQL

`insert`（新增）、`update`（修改）、`delete`（删除）

### 2. 对应 Java 方法

`Statement/PreparedStatement.executeUpdate(String sql)`

### 3. 方法作用

执行**写操作**，对数据进行增删改

### 4. 返回值

`int` 类型 → **受影响的行数**（改了几行、删了几行、新增了几行）

### 5. 代码示例（结合你写的代码）

```java
// 1. DML：update 修改数据
int rows = statement.executeUpdate("update user set age=25 where id=1");
// 2. DML：insert 新增数据
int rows2 = statement.executeUpdate("insert into user(username,name) values('zhangsan','张三')");
// 3. DML：delete 删除数据
int rows3 = statement.executeUpdate("delete from user where id=5");

System.out.println("影响行数：" + rows); // 输出 1
```

------

# 二、DQL 语句（查询）→ 执行方法：`executeQuery()`

### 1. 适用 SQL

`select` 查询语句

### 2. 对应 Java 方法

`Statement/PreparedStatement.executeQuery(String sql)`

### 3. 方法作用

执行**读操作**，从数据库查询数据

### 4. 返回值

`ResultSet` 结果集对象 → **封装了查询到的所有数据**

### 5. 代码示例（你写的预编译查询）

```java
// DQL：select 查询
ResultSet rs = statement.executeQuery("select * from user where id = 1");

// 遍历结果集获取数据
while(rs.next()){
    //getXxX 根据字段来获取对应数据
    int id = rs.getInt("id");
    String name = rs.getString("name");
}
```

### ⚠️ 铁律

**查询语句绝对不能用 executeUpdate ()！否则直接报错！**

![](G:\MySQL笔记\assets\ResultSet结果集对象的解析.jpg)

------

# 三、DDL 语句（库表操作）→ 执行方法：`executeUpdate()`

### 1. 适用 SQL

`create`（建表 / 建库）、`alter`（修改表）、`drop`（删表）、`truncate`（清空表）

### 2. 对应 Java 方法

`Statement.executeUpdate(String sql)`

### 3. 方法作用

执行**结构操作**，修改数据库 / 表的结构

### 4. 返回值

`int` 类型 → **固定返回 0**（因为 DDL 不操作数据，没有影响行数）

### 5. 代码示例

```java
// DDL：创建表
int result = statement.executeUpdate("create table student(id int primary key)");
// DDL：删除表
int result2 = statement.executeUpdate("drop table student");

System.out.println(result); // 输出 0
```

------

# 四、补充：通用方法 `execute()`（了解即可，企业不用）

所有 SQL 都能执行，返回`boolean`：

- `true` → 执行的是**DQL 查询**，有结果集（无论是否查询到有数据，`executeQuery`方法都会返回一个封装了数据的结果集对象`ResultSet`，那么只要是创建了该结果集对象，执行的是**DQL 查询**一定就会返回`true`
- `false` → 执行的是**DML/DDL**，无结果集

```java
boolean flag = statement.execute("select * from user");
if(flag){
    ResultSet rs = statement.getResultSet(); // 获取查询结果
}
```

✅ 缺点：繁琐，企业开发**完全不用**，只做了解！

------

# 五、终极对照表

| SQL 分类 |       代表语句       |   Java 执行方法   |       返回值        |    核心作用     |
| :------: | :------------------: | :---------------: | :-----------------: | :-------------: |
| **DML**  | insert/update/delete | `executeUpdate()` |   int（影响行数）   |   增删改数据    |
| **DQL**  |        select        | `executeQuery()`  | ResultSet（结果集） |    查询数据     |
| **DDL**  |  create/alter/drop   | `executeUpdate()` |    int（固定 0）    | 操作表 / 库结构 |

------

# 六、老师敲黑板（3 个易错点）

1. **查询必用 executeQuery ()**，用其他方法直接报错；
2. **增删改 + 建表删表，都用 executeUpdate ()**；
3. DDL 执行后返回`0`是正常的，不是执行失败！