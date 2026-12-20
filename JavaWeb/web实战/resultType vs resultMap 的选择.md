在**`Mybatis`中`resultType`只能做自动映射，当自动映射满足不了业务，就手动写`resultMap`**，但是要把边界条件理清楚，手动指定字段该往哪那个成员属性进行封装。

![](G:\JavaWeb\asset\resultMap手动映射.png)



|           属性            |                    作用                    |
| :-----------------------: | :----------------------------------------: |
|      resultMap 的 id      |     映射规则的名字，供 select 标签引用     |
|     resultMap 的 type     |    指定映射要封装成的**主 Java 实体类**    |
|   collection 的 ofType    | 指定集合 List 内部元素的类型（集合的泛型） |
| 子标签`<id column="xxx">` | 数据库主键字段，MyBatis 用来识别、去重对象 |

# MyBatis resultMap 之 collection 一对多封装笔记

## 业务场景

多表联查，SQL 返回**多行扁平数据**。一条员工主记录，对应多条工作经历子记录；需要封装：主实体`Emp`，内部包含子对象集合`List<EmpExpr> exprList`。

## 整体工作流程

1. SQL 执行，返回多行扁平的查询结果。
2. `resultMap`中`<id column="id">`：**依靠 id 列的值识别、去重，判断哪些行属于同一个 Emp 主对象**。
3. 普通基础列映射，赋值给 Emp 的 id、name 等基础属性。
4. `<collection>`标签：把子表前缀字段（示例`ee_*`）封装成子对象`EmpExpr`，存入 Emp 的`exprList`集合。



## 案例演示

### SQL 查询返回的数据库结果（3 行记录，同一个员工 3 段工作经历）

|  id  | name | ee_id | ee_company | ee_job |
| :--: | :--: | :---: | :--------: | :----: |
|  1   | 张三 |  10   |    阿里    |  开发  |
|  1   | 张三 |  11   |    腾讯    |  测试  |
|  1   | 张三 |  12   |    百度    |  产品  |

### MyBatis 处理逻辑

1. 通过`<id column="id">`识别：3 行的主 id 全部为`1`，**只创建 1 个 Emp 对象，不会生成 3 个 Emp**。
2. 将每行`ee_*`字段分别封装为 3 个独立`EmpExpr`子对象。
3. 全部子对象添加到`Emp.exprList`集合。

## 📌两层`<id>`标签分工（补充新增）

两层`<id>`互相独立，各司其职：

1. **外层顶层`<id column="id">`**：用于判断是否为同一个 Emp 主对象，完成主对象去重。
2. **`<collection>`内部`<id column="ee_id">`**：用于判断是否为同一个 EmpExpr 子对象，完成子对象去重。