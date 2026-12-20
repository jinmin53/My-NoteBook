![](G:\苍穹外卖\assets\redis Set集合操作命令.png)

![](G:\苍穹外卖\assets\Java程序演示RedisSet的操作.png)

# Redis Set 集合命令

Set 集合特点：存储字符串，**无序，元素不能重复**。重复添加相同元素会直接忽略，不会报错；读取出来的顺序和插入顺序不一定相同。

1. **SADD key member1 [member2]**

   向集合添加一个或者多个成员。

- 如果成员已经存在，直接忽略，不会报错。
- key 不存在，自动创建集合。

```
# 加入a b c，重复的a会被忽略
sadd myset a b c a
```

2. **SMEMBERS key**

返回集合中全部成员。

> 注意：输出是无序的，和插入顺序无关。

```
smembers myset
```

3. **SCARD key**

获取集合内成员的总个数（集合长度），key 不存在返回 0。

```
scard myset
```

4. **SINTER key1 [key2]**

求多个集合的交集，返回同时存在于所有集合中的元素。

> 例：`set1 {1,2,3}，set2 {2,3,4}，交集结果：`2 3

```
sinter set1 set2
```

5. **SUNION key1 [key2]**

求多个集的并集，合并全部集合元素，自动去重。

> 例：`set1 {1,2,3}，set2 {2,3,4}，并集结果：1 2 3 4`

```
sunion set1 set2
```

6. **SREM key member1 [member2]**

删除集合中一个或多个指定成员。成员不存在不会报错。

```
srem myset a c
```
