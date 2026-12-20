# RedisTemplate 如何封装 Redis 五大类型

`RedisTemplate`通过`opsForXXX()`方法，为每一种 Redis 数据类型单独封装一套操作对象，每个对象内置对应命令方法：

|           Java 方法           |    返回对象     | 对应 Redis 类型 |        作用        |
| :---------------------------: | :-------------: | :-------------: | :----------------: |
| `redisTemplate.opsForValue()` | ValueOperations |  String 字符串  |      set、get      |
| `redisTemplate.opsForList()`  | ListOperations  |    List 列表    | leftPush、rightPop |
|  `redisTemplate.opsForSet()`  |  SetOperations  |  Set 无序集合   |    add、members    |
| `redisTemplate.opsForZSet()`  | ZSetOperations  |  ZSet 有序集合  |     add、range     |
| `redisTemplate.opsForHash()`  | HashOperations  |    Hash 哈希    |      put、get      |



![](G:\苍穹外卖\assets\Java程序演示Redis字符串的操作.png)



![](G:\苍穹外卖\assets\Java程序演示Redis哈希的操作.png)



![](G:\苍穹外卖\assets\Java程序演示Redis列表的操作.png)



![](G:\苍穹外卖\assets\Java程序演示RedisZSet的操作.png)



![](G:\苍穹外卖\assets\Java程序演示通用命令的操作.png)