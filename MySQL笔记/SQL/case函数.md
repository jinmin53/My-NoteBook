**语法如下：**

```sql
(CASE 字段
    WHEN 值1 THEN 结果1
    WHEN 值2 THEN 结果2
    ELSE 默认结果
END) as 字段别名
```

**当然，`case`函数不仅限于使用在`select`查询语句中，还可以使用在`update`语句：**

```sql
UPDATE emp SET job = 
    CASE id
        WHEN 1 THEN 2
        WHEN 2 THEN 3
        ELSE job
    END;
```

代码示例：

```sql
-- 第一种实现方式
-- job：1（班主任） 2（讲师） 3（学工主管） 4（教研主管） 5（咨询师）
select
    case job
        when 1 then '班主任'
        when 2 then '讲师'
        when 3 then '学工主管'
        when 4 then '教研主管'
        when 5 then '咨询师'
        else '其他'
    end as job
    ,count(*) as part from emp group by job order by part asc;
    
 -- 第二种实现方式
 -- 拓展方向来说这种更好，第一种只能等值匹配，第二种可以在范围内匹配
 -- 如 when job>1 and job <10 then...   
 -- job：1（班主任） 2（讲师） 3（学工主管） 4（教研主管） 5（咨询师）
select
    case when job=1 then '班主任'
        when job=2 then '讲师'
        when job=3 then '学工主管'
        when job=4 then '教研主管'
        when job=5 then '咨询师'
        else '其他'
        end job
    ,count(*) as part from emp group by job order by part asc;
```

流程是：
先分组：按 job 的原始值 1, 2, 3, 4, 5 进行分组，count(*) 统计每组的数量。再转换：分组完成后，SELECT 中的 CASE 才把每组的 job 数字替换成中文显示

执行结果：

![](G:\MySQL笔记\assets\case函数运行结果.jpg)

对于上面的结果来说，如果此时我想要将每个职位和其对应的数量返回给客服端来渲染成柱状图那又该怎么做？对于下面的代码来说，每一行的`job=x`以及`part=x`是同一个Map集合的两个键值对，按照这种方式可以让职位与其数量一一对应。

```java
// mapper持久层方法
List<Map<String,Object>> countEmpJobData();
```

补充：为什么`Map<String,Object>`的值类型是`Object`，因为`job=x`以及`part=x`一个对应的值是String类型，一个对应的值是long（`count(*) 返回的是 Long，不是 Integer`），所以用`Object`来接收。

![](G:\MySQL笔记\assets\将多个字段数据封装到map集合2.jpg)

![](G:\MySQL笔记\assets\将多个字段数据封装到map集合.jpg)
