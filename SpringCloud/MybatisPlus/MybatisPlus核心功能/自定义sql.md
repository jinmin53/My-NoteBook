![](G:\SpringCloud\assets\自定义sql.png)

# MyBatisPlus 自定义 SQL

## 核心思想

当业务 SQL 比较复杂，**MP 自带的 BaseMapper 方法不够用**，需要自己写 SQL（写在 Mapper.xml 里），但又不想手动拼接复杂的 where 条件。 这时可以：**用 Wrapper 构造 where 条件，剩下的 SQL 主体自己写，最后把 Wrapper 拼接好的 where 片段注入到自定义 SQL 里面**。