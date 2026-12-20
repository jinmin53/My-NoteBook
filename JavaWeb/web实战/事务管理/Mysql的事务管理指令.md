![](G:\JavaWeb\asset\Mysql的事务管理指令.png)

![](G:\JavaWeb\asset\Mysql的事务管理指令的小结.png)

## MySQL 原生事务

MySQL 提供原生 SQL 指令手动控制事务，核心 3 个指令：

1. 开启事务：`start transaction;` / `begin;`
2. 提交事务：`commit;`：全部 SQL 执行成功，数据修改永久保存到数据库
3. 回滚事务：`rollback;`：操作出错，撤销本组所有 SQL 的修改，恢复原始数据。

业务场景：新增员工，需要执行两条 insert 语句：插入员工基础信息到`emp`表、插入员工工作经历到`emp_expr`表。

> 重点问题：开启事务之后，两条 SQL 有一条执行出错，**不去执行 rollback，反而执行 commit，会发生什么？**
>
> MySQL 会把已经执行成功的那条 SQL 直接提交生效。就会出现：员工基础信息保存成功，但是员工工作经历插入失败，数据库出现残缺的脏数据，事务的原子性就被破坏。

> 补充：MySQL 默认是自动提交模式，每一条增删改语句执行完自动 commit；一旦手动执行`start transaction`开启事务，本次会话就关闭自动提交，必须手动执行`commit`或者`rollback`才算结束事务。