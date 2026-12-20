![](G:\MySQL笔记\assets\DDL数据库操作指令.jpg)

![](G:\MySQL笔记\assets\DDL的注意事项.jpg)

![](G:\MySQL笔记\assets\DDL-表操作-查询.jpg)

![DDL-表操作-创建](G:\MySQL笔记\assets\DDL-表操作-创建.jpg)

在 MySQL 中，`COMMENT` 是用于给**字段 / 表添加描述性注释**的属性，它后面的注释内容属于**字符串常量**。

MySQL 的语法规则明确要求：**所有字符串常量必须用引号（单引号 `'` 或双引号 `"`）包裹**，否则 MySQL 会将其识别为「标识符」（如列名、关键字），导致语法解析失败。

------

## 一、错误写法 vs 正确写法

### 1. 错误写法（不加引号）

```sql
-- 错误：注释内容"性别"未加引号，MySQL会直接报错
create table emp(
    id int comment '编号',
    workno varchar(10) comment '工号',
    name varchar(10) comment '姓名',
    gender varchar(2) comment 性别  -- 无引号，语法错误
);
```

报错信息示例：`You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '性别' at line 6`

### 2. 正确写法（加单引号，标准推荐）

```sql
-- 正确：单引号包裹注释内容，符合ANSI SQL国际标准，全数据库兼容
create table emp(
    id int comment '编号',
    workno varchar(10) comment '工号',
    name varchar(10) comment '姓名',
    gender varchar(2) comment '性别'  -- 单引号包裹，语法正确
);
```

### 3. 补充：双引号的写法（不推荐）

部分 MySQL 环境支持双引号包裹（需符合`sql_mode`配置），但**双引号在 Oracle、SQL Server 等其他关系型数据库中，通常用于表示标识符（表名 / 列名）**，兼容性极差，因此强烈推荐统一使用单引号。

```sql
-- 仅部分MySQL环境支持，不推荐
gender varchar(2) comment "性别"
```

------

## 二、补充说明

1. 表级注释同样需要引号：不仅字段级`COMMENT`需要加引号，给整张表加注释时也必须遵循该规则：

   ```sql
   create table emp(
       id int comment '编号',
       workno varchar(10) comment '工号',
       name varchar(10) comment '姓名',
       gender varchar(2) comment '性别'
   ) comment '员工信息表';  -- 表级注释，必须加单引号
   ```

   

2. **注释内容无限制**：只要用引号包裹，注释可以是中文、英文、数字、特殊符号，MySQL 支持 UTF-8 等字符集的任意合法文本。



![](G:\MySQL笔记\assets\约束.jpg)

**注意：==一张表最多只能有 1 个主键==，如果想要主键自增可以在`primary key`后面添加关键字`auto_increment`**。==**一个字段可以在数据类型后定义多个约束，约束之间用空格进行隔开。**==在设计一张表时，我们通常还会添加上三个基础字段，分别是`id 主键`、`create_time 创建时间`、`update_time 最后修改时间`。

------

![](G:\MySQL笔记\assets\DDL-表结构-查询、修改、删除.jpg)

**下面是SQL语句的代码演示：**

![](G:\MySQL笔记\assets\使用DDL语句修改表的SQL语句演示.jpg)
