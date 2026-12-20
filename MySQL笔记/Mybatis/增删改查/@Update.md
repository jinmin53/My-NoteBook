![](G:\MySQL笔记\assets\Mybatis（@Update）.jpg)

把要更新的数据封装到一个`User`实体类中，`#{}`中的参数是要和`User`类中的属性名`username`、`password`、`name`、`age`、`id`相互对应。

注：实体类中成员变量的定义顺序可以不和`#{}`占位符所定义的顺序一致。只需要保证`#{}`中的参数名和实体类中的成员变量名称一致就行。