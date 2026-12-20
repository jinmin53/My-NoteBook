![](G:\JavaWeb\asset\动态SQL语句.png)

![](G:\JavaWeb\asset\动态SQL语句set标签.png)

## 🆚对比 `<set>` 和 `<where>`

|   标签    |              标签内部全部条件不成立               |         自带功能         |
| :-------: | :-----------------------------------------------: | :----------------------: |
|  `<set>`  | **仍然输出 SET 关键字**，生成`SET `，SQL 语法报错 |     去除末尾多余逗号     |
| `<where>` |        **不会生成 WHERE 关键字**，SQL 正常        | 去除开头多余`and` / `or` |

> 为什么两者行为不一样：
>
> - 更新操作：set 为空代表**没有字段需要修改**，属于异常业务，MyBatis 不会帮你兜底。
> - 查询操作：where 为空代表**不需要过滤条件，查询全部数据**，属于正常业务场景。

注：因为动态`SQL`的语法比较复杂，所以在实际开发中建议把`SQL`语句写在XML映射文件中。



![](G:\JavaWeb\asset\动态SQL语句forEach.png)

![](G:\JavaWeb\asset\动态SQL语句forEach中close和open属性.png)

![](G:\JavaWeb\asset\动态SQL语句forEach小结.png)