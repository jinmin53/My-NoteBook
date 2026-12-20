![恰当的数据类型示例1](G:\Redis实战\assets\恰当的数据类型示例1.png)

![](G:\Redis实战\assets\恰当的数据类型示例2.png)

补充：想要设置`hash-max-ziplist-entries`需要在`Redis-cli`客户端中执行

```shell
-- 设置上限为1000，重启之后会失效
config set hash-max-ziplist-entries 1000

-- 获取当前的hash-max-ziplist-entries上限
config get hash-max-ziplist-entries
```

![](G:\Redis实战\assets\恰当的数据类型示例2的解决方案1.png)

![](G:\Redis实战\assets\恰当的数据类型示例2的解决方案2.png)



