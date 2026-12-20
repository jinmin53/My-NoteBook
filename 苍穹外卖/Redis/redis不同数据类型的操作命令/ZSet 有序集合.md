![](G:\苍穹外卖\assets\Redis ZSet 有序集合.png)

![](G:\苍穹外卖\assets\Java程序演示RedisZSet的操作.png)

# Redis ZSet 有序集合

特点：

成员`member`是字符串，**成员不能重复**；每个成员绑定一个`double`类型的分数`score`，Redis 依靠 score 完成排序。

> ⚠️注意：member 不能重复，但是**score 分数可以多个元素相同**。

### 1. ZADD key score1 member1 [score2 member2]

向有序集合添加成员。

语法顺序：**分数在前，成员在后，不要写反**。

- 如果 member 已经存在，会更新该成员的 score 分数。
- key 不存在会自动创建有序集合。

```
zadd myzset 10 a 20 b 15 c
```

存入：a (10)、b (20)、c (15)，内部自动按 score 从小到大排序。



### 2. ZRANGE key start stop [WITHSCORES]

按下标区间返回成员，**默认按照分数从小到大升序输出**。

- `start`、`stop`是索引下标，从 0 开始；`-1`代表最后一个元素。
- `WITHSCORES`可选参数：带上就会同时打印出成员和它对应的分数。

```
# 获取全部成员，只显示member
zrange myzset 0 -1

# 获取全部成员，同时显示分数
zrange myzset 0 -1 WITHSCORES
```



### 3. ZINCRBY key increment member

给指定成员的 score 加上增量`increment`。

- increment 写正数：加分；写负数：减分。
- 如果这个 member 原本不存在，直接新建成员，分数等于 increment。

```
# a的分数 +5
zincrby myzset 5 a

# b的分数 -3
zincrby myzset -3 b
```



### 4. ZREM key member [member ...]

删除有序集合中的成员，写成员 member，**不是写分数**。

成员不存在也不会报错。

```
zrem myzset a c
```