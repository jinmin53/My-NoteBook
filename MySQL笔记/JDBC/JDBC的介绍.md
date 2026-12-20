![](G:\MySQL笔记\assets\JDBC.jpg)

## 一、Java 里用什么操作关系型数据库？

分两类：**最底层原生技术 + 上层封装框架**

### 1. 底层核心：**JDBC**

所有 Java 操作数据库，**底层本质全是 JDBC**，是官方原生标准。

### 2. 主流框架（都是封装了 JDBC，简化开发）

就是 PPT 里左边这 4 个，饼图也显示了市场占比：

1. **MyBatis**：最火，占 46%，企业用得最多
2. **MyBatis‑Plus**：MyBatis 的增强版，更简单，占 24.2%
3. **Spring Data JPA**：简化 CRUD，占 11.7%
4. **Hibernate**：老牌 ORM 框架，占 7.3%

一句话：**框架 = 帮你把繁琐的 JDBC 代码包装好，你直接调用就行**

------

## 二、JDBC 到底是什么？（重点）

### 全称

**Java DataBase Connectivity → Java 数据库连接**

### 大白话解释

**JDBC 就是 Java 官方定的一套「标准接口 / 规矩」，是 Java 和数据库之间的桥梁**



### 核心作用

让 Java 程序可以：**连接数据库、执行 SQL 语句、拿到查询结果**

### 一句话总结

- **JDBC：Java 原生、最底层的数据库操作标准，所有框架底层都依赖它**
- MyBatis、MyBatis‑Plus 只是帮你把 JDBC 复杂的重复代码写好了，不用你手写
- 因此当我们想操作数据库，我们只需要引入`Mysql`的驱动依赖，也就是`JDBC`的实现

![](G:\MySQL笔记\assets\JDBC的介绍.jpg)

------

## 三、层级关系（小白必懂）

`Java代码` → `MyBatis/MyBatis‑Plus`（封装）→ `JDBC`（底层）→ `数据库`

