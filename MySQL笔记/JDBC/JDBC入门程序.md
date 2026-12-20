![](G:\MySQL笔记\assets\JDBC入门程序.jpg)

```java
public class JdbcTest {


    //定义方法
    @Test
    public void testUpdate() throws Exception {

        //注册Mysql驱动(利用反射把mysql驱动从硬盘加载到内存中)
        Class.forName("com.mysql.cj.jdbc.Driver");

        //使用jdbc来去连接mysql数据库
        String url = "jdbc:mysql://localhost:3306/web01";
        String username = "root";
        String password = "";

        //获取到连接mysql数据库的对象
        Connection connection = DriverManager.getConnection(url, username, password);

        //获取到执行sql语句的对象
        Statement statement = connection.createStatement();

        //传入我们要执行的sql语句
        int i = statement.executeUpdate("update user set age = 25 where id = 1");
        System.out.println("sql执行完毕，影像的记录数为" + i);

        //释放资源，关流
        statement.close();
        connection.close();

    }

}
```



补充：`executeUpdate()` 方法**就是专门用来执行 DML 语句的**，可以执行：

1. **`insert`**（新增数据）
2. **`update`**（修改数据）
3. **`delete`**（删除数据）