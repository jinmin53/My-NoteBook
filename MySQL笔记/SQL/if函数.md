![](G:\MySQL笔记\assets\if流程控制函数.jpg)

# MySQL IF () 函数

> 注意：这是**IF () 函数（带小括号）**，可以写在`select`、`where`里

## 语法

```sql
IF(判断条件, 条件成立返回的值, 条件不成立返回的值) as 别名
```

一共**3 个参数，缺一不可**，它只能处理**二选一**的场景。



### 示例 1：性别转换（二分支）

```sql
gender=1 → 男性员工；其他全部 → 女性员工
```

```sql
select IF(gender=1,'男性员工','女性员工') from emp;
```



### 搭配 group by，对应统计需求

```sql
select
IF(gender=1,'男性员工','女性员工'),
count(*)
from emp
group by gender;
```



## IF 函数的短板：只能 2 个分支

如果有 3 种及以上结果，`IF()`没有多分支语法，**只能嵌套 IF**。

比如：1 = 男，2 = 女，其他 = 未知性别

```sql
select IF(gender=1,'男性员工',IF(gender=2,'女性员工','未知性别')) from emp;
```

> 缺点：分支一多，会疯狂嵌套，代码阅读非常糟糕。
>
> ✅ 规则：**超过 2 种判断，优先使用 CASE 搜索表达式，不要嵌套 IF 函数**。