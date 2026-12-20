![](G:\MySQL笔记\assets\Mybatis（@Insert）.jpg)

把要添加的数据封装到一个`User`实体类中，`#{}`中的参数是要和`User`中的`username`、`password`、`name`、`age`相互对应。如果表中的`id`是主键自增，则在`User`实体类中可以不用传递`id`。

补充：上面的这种用法是有前提的，如果形参中只有User一个对象那么确实是可以通过#{username}直接获取成员属性，但如果形参是`(User user,String codex)`，那么这个时候就必须通过@param注解给两个形参都得起别名才能正常使用，如`(@Param("user") User user,@Param("codex") String codex)`，那么此时想获取到User中的username就得使用别名来获取`#{user.username}`。
