## 先看代码：

```java
package com.itheima;

import org.junit.jupiter.api.Test;
import pojo.User;

import java.sql.*;

public class JdbcTest {


    //定义方法(采用硬编码的方式定义的sql语句)
    @Test
    public void testUpdate() throws Exception {

        //注册Mysql驱动(利用反射把mysql驱动从硬盘加载到内存中)
        Class.forName("com.mysql.cj.jdbc.Driver");

        //定义连接信息
        String url = "jdbc:mysql://localhost:3306/web01";
        String username = "root";
        String password = "";

        //获取到连接mysql数据库的对象
        Connection connection = DriverManager.getConnection(url, username, password);

        //获取到执行sql语句的对象
        Statement statement = connection.createStatement();

        //传入我们要执行的sql语句
        int i = statement.executeUpdate("update user set age = 25 where id = 1");
        System.out.println("sql执行完毕，影响的记录数为" + i);

        //释放资源，关流
        statement.close();
        connection.close();

    }
	//------------------------------------------------------------------------------
    //定义方法(采用预编译的方式定义的sql语句)
    public void toQuery() throws Exception{

        //注册Mysql驱动(利用反射把mysql驱动从硬盘加载到内存中)
        Class.forName("com.mysql.cj.jdbc.Driver");

        //使用jdbc来去连接mysql数据库
        String url = "jdbc:mysql://localhost:3306/web01";
        String username = "root";
        String password = "";

        //打开链接
        System.out.println("正在链接数据库......");
        Connection conn = DriverManager.getConnection(url, username, password);

        //定义sql语句
        String sql = "select id, username, password, name, age from user where username = ? and password = ?";

        //获取预编译sql语句的对象，提前把SQL发给数据库编译，后续才会进行占位符的填充
        //PreparedStatement是Statement的子类对象
        PreparedStatement stmt = conn.prepareStatement(sql);

        //为sql语句中的占位符进行填充
        stmt.setString(1,"daqiao");
        stmt.setString(2,"123456");

        //获取从数据库中查询回来的结果集
        ResultSet rs = stmt.executeQuery();

        //循环遍历query这个结果集
        while (rs.next()){
            //通过ResultSet的getXxx 方法来获取每一行数据中字段的值
            //获取到所对应的值之后再封装成一个User对象
            User user = new User(
                    rs.getInt("id"),
                    rs.getString("username"),
                    rs.getString("password"),
                    rs.getString("name"),
                    rs.getInt("age")
            );

            //封装好之后再打印User对象
            System.out.println(user);
        }
        //关流
        rs.close();
        stmt.close();
        conn.close(); //最先开的要最后关
    }
}
```



# 课堂精讲：JDBC 两种 SQL 执行方式 全解（Statement VS PreparedStatement）

同学们，安静！今天我们把 **硬编码（Statement）和预编译（PreparedStatement）** 这两种执行 SQL 的方式彻底讲透！结合咱们写的代码，逐行拆解、对比优缺点，保证大家以后开发知道该用谁、为什么用！

先给大家定个总基调：

==**Statement 是老式写法（硬编码），PreparedStatement 是新式标准写法（预编译），企业开发 99.9% 用后者！**==

------

# 一、第一种方式：硬编码 —— `Statement`

对应代码：`testUpdate()` 方法

## 1. 核心定义

**静态 SQL 硬编码**：把 SQL 语句**直接写死在代码里**，没有任何占位符，SQL 是固定的字符串。

## 2. 代码逐行讲解（结合你的代码）

```java
// 1. 获取执行SQL的对象：Statement 专门执行 硬编码SQL
Statement statement = connection.createStatement();

// 2. 执行SQL：直接把完整SQL字符串塞进方法里
int i = statement.executeUpdate("update user set age = 25 where id = 1");
```

## 3. 核心用法

- 只能执行**固定不变的静态 SQL**
- 没有占位符，要改条件必须**手动拼接字符串**
- 执行 DML（增删改）用：`executeUpdate()`
- 执行 DQL（查询）用：`executeQuery()`

## 4. ❌ 致命缺点（敲黑板！必记）

1. 代码冗余，维护难

   想改 id=2，必须改代码里的 SQL 字符串，重新编译。

2. SQL 注入漏洞（最大安全问题）

   比如登录时拼接账号密码，黑客可以用特殊字符绕过验证。

3. 性能极低

   每执行一次 SQL，数据库都要重新编译一次。

------

# 二、第二种方式：预编译 —— `PreparedStatement`

对应代码：`toQuery()` 方法

## 1. 核心定义

**动态预编译 SQL**：SQL 语句中用 `?` 作为**占位符**，先把 SQL 框架发给数据库编译，再动态填充参数。

它是 `Statement` 的**子接口**，功能更强、更安全。

## 2. 代码逐行讲解（结合你的代码）

```java
// 1. 定义SQL：用 ? 代替变量（占位符，顺序从1开始！）
String sql = "select * from user where username = ? and password = ?";

// 2. 获取预编译对象：提前把SQL发给数据库编译
PreparedStatement stmt = conn.prepareStatement(sql);

// 3. 填充占位符：setXxx(占位符编号, 值)，类型安全匹配
stmt.setString(1,"daqiao");  // 为第1个? 赋值
stmt.setString(2,"123456"); // 再为第2个? 赋值

// 4. 执行SQL：这里不用传SQL！因为已经预编译过了
ResultSet rs = stmt.executeQuery();
```

## 3. 核心用法

1. SQL 中**不确定的值用 `?` 代替**（不能加引号）

   

2. 用 `setXxx(占位符位置编号, 值)`赋值：

   - `setString()`：字符串

   - `setInt()`：数字

   - 索引**从 1 开始**，不是 0！

     

3. 执行方法：

   - DML：`executeUpdate()`

   - DQL：`executeQuery()`

     ✅ 注意：执行时不用传 SQL！

   

## 4. ✅ 三大优点（必背）

1. 根绝 SQL 注入，绝对安全

   参数会被自动转义，黑客无法破坏 SQL 结构。

2. 性能极高

   SQL 只编译一次，多次执行直接复用，速度快很多。

3. 代码优雅、易维护

   不用拼接字符串，可读性拉满，改参数只改 set 方法。

------

# 三、终极对比表

|  对比维度  | Statement（硬编码）  | PreparedStatement（预编译） |
| :--------: | :------------------: | :-------------------------: |
|  SQL 写法  | 直接写死，拼接字符串 |     用`?`占位，动态赋值     |
|   安全性   |  ❌ 有 SQL 注入风险   |         ✅ 绝对安全          |
|    性能    |   ❌ 每次都重新编译   |    ✅ 编译一次，复用执行     |
| 代码可读性 |    ❌ 差，拼接混乱    |       ✅ 优雅，易维护        |
|  企业使用  |      ❌ 淘汰不用      |         ✅ 标准首选          |

------

# 四、关键补充（易错点）

1. 占位符规则

   `PreparedStatement`的 `?`只能代替字段值，不能代替表名、关键字。

2. 赋值索引

   第一个 `?`是 1，第二个是 2，千万不要从 0 开始！

3. 执行方法

   - `Statement`：`executeUpdate(需要传递完整SQL)`
   - `PreparedStatement`：`executeUpdate()` / `executeQuery()` **不需要再传 SQL，因为在此之前已经使用`setXxx`**方法对占位符进行赋值操作。

   

------

# 五、老师总结（一句话记住）

1. **硬编码 Statement**：老式、不安全、性能差，**禁止在项目中使用**；
2. **预编译 PreparedStatement**：安全、高效、优雅，**JDBC 开发唯一标准写法**！

以后写 JDBC 代码，**直接用 PreparedStatement**，别再用 Statement 啦！



# 课堂补充精讲：ResultSet 结果集（专门给你把这块讲透）

同学们，刚才讲 `PreparedStatement` 时，**ResultSet 是查询最核心的收尾对象**，我现在专门拿出来，逐行、逐个方法给大家讲清楚，保证所有人听懂！

------

## 一、ResultSet 到底是什么？

**ResultSet 是 JDBC 的查询结果集对象**

大白话：

我们执行 `select` 查询后，数据库把查到的**所有行、所有列数据**，打包成一张**虚拟的二维表格**，这个表格就是 `ResultSet`。

- 一行 = 一条用户数据
- 一列 = 一个字段（id、用户名、密码、姓名、年龄）

它**只在 DQL 查询（select）中出现**，增删改（DML）、建表（DDL）不会用到它。

------

## 二、2 个核心方法（必背，你代码里全用到了）

### 1. `rs.next()` —— 移动游标，判断有没有下一行数据

#### 作用

1. 数据库默认游标**在第一行数据的上面**（初始位置没有数据）

2. 调用一次 `next()`，游标**向下移动一行**

3. 返回值：

   - `true`：**当前行有数据**，可以读取
   - `false`：**已经到表格末尾，没有下一行了**

   

#### 为什么用 `while(rs.next())`？

循环：**只要还有下一行数据，就一直读**，读完自动停止。

------

### 2. `rs.getXxx("字段名")` / `rs.getXxx(列索引)` —— 读取当前行的字段值

`Xxx` 对应数据类型，**什么类型的字段，就用什么 get 方法**：

- `getInt("id")`：读取 int 类型的 id
- `getString("username")`：读取字符串类型的用户名、密码、姓名
- `getInt("age")`：读取 int 类型的年龄

#### 两种取值方式（推荐第一种）

1. 按**字段名取**：`rs.getInt("id")` → 可读性强，**推荐**
2. 按**列索引取**：`rs.getInt(1)` → 索引**从 1 开始**，例如：第一列 id → 索引 1，第二列 username → 索引 2不推荐（顺序一变就报错）

------

## 三、结合你写的代码，逐行拆解完整流程

```java
// 1. 执行查询，拿到ResultSet虚拟表格
ResultSet rs = stmt.executeQuery();

// 2. 循环：游标不断下移，有数据就读，没数据退出
while (rs.next()){
    // 3. 读取【当前游标所在这一行】的每一个字段
    User user = new User(
            rs.getInt("id"),         // 读当前行的id
            rs.getString("username"),// 读当前行的用户名
            rs.getString("password"),// 读当前行的密码
            rs.getString("name"),     // 读当前行的姓名
            rs.getInt("age")          // 读当前行的年龄
    );
    System.out.println(user);
}
```

### 完整执行步骤（模拟数据库数据）

数据库 2 条数据：

|  id  | username | password | name | age  |
| :--: | :------: | :------: | :--: | :--: |
|  1   |  daqiao  |  123456  | 大乔 |  22  |
|  2   | xiaoqiao |  123456  | 小乔 |  18  |

1. 初始：游标在**第 0 行（无数据）**
2. 第一次 `rs.next()` → 游标到第 1 行，返回`true` → 读取大乔数据
3. 第二次 `rs.next()` → 游标到第 2 行，返回`true` → 读取小乔数据
4. 第三次 `rs.next()` → 游标到表格末尾，返回`false` → 循环结束

------

## 四、3 个超级重要的易错点（敲黑板！）

1. 游标初始位置在第一行上面

   不调用 `rs.next()`，直接取值，一定会报错！

2. 列索引从 1 开始，不是 0

   第一列 id → 索引 1，第二列 username → 索引 2

3. 关闭顺序：ResultSet → PreparedStatement → Connection

   必须先关结果集，再关语句对象，最后关连接，顺序不能乱！

```java
rs.close();
stmt.close();
conn.close();
```

------

## 五、一句话总结

`ResultSet` = 数据库查出来的**虚拟表格**

- `next()`：往下走一行，看有没有数据
- `getXxx()`：读当前这一行的字段
- 配合 `while` 循环，把表格里所有数据全部读完