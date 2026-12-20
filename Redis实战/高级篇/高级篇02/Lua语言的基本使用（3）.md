![](G:\Redis实战\assets\Nginx+lua.png)

前言：在前面我们学习了基于`Caffeine`本地缓存技术来在`Tomcat`中进行数据的缓存，这部分使用的是`java`代码来进行编写的，现在如果要在`Nginx`实现本地缓存则**需要`lua`脚本**来进行代码的编写。

![](G:\Redis实战\assets\初始lua（高级篇）.png)

![](G:\Redis实战\assets\lua（hello world）.png)

![](G:\Redis实战\assets\lua的数据类型.png)

![](G:\Redis实战\assets\lua中变量的定义.png)

![](G:\Redis实战\assets\lua中的循环.png)

![](G:\Redis实战\assets\lua中如何定义函数.png)

`python`中的逻辑运算符和`lua`是一样的，都是`and、or、not`来替代`&&、||、！`符号。

![](G:\Redis实战\assets\lua中条件控制语句编写.png)

补充：多分支：if ... elseif ... else ... end

注意：`elseif` 是**连写**的，中间不能加空格，这是 Lua 的固定语法，写错会直接报错。

```lua
if 条件1 then
    -- 条件1为真执行
elseif 条件2 then
    -- 条件2为真执行
elseif 条件3 then
    -- 条件3为真执行
else
    -- 所有条件都不满足时执行
end
```

