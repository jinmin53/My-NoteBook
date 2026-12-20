![](G:\Redis实战\assets\使用Stream消息队列完善异步秒杀.png)

`lua`脚本

```lua
-- 接收优惠卷id的变量
local voucherId = ARGV[1]

-- 接收用户id
local userId = ARGV[2]

-- 接收订单id
local orderId = ARGV[3]

-- 定义库存key，在lua语言中，字符串的拼接是使用 ..
local stockKey = 'seckill:stock:' .. voucherId

-- 定义存储用户id集合的key，一个用户是可以在不重复的情况下，抢购其它的优惠卷
-- 所以是要用voucherId来去区分不同的优惠卷对应不同抢购的用户
local orderKey = 'seckill:order:' .. voucherId


-- 判断库存是否充足
-- 注意：库存是使用String来进行存储的，所以要对获取的结果进行转换为数字来计算
if(tonumber((redis.call('get',stockKey))) <= 0) then
    -- 库存不足返回1
    return 1
end

-- 判断用户是否下过单
-- redis中的sismember命令用户判断元素是否存在于集合内，不存在返回0，存在返回1
if(redis.call('sismember',orderKey,userId) == 1) then
    -- 如果存在
    return 2
end

-- 当代码走到这里时，则需要扣减库存
redis.call('incrby',stockKey,-1)

-- 将userId存入set集合中
redis.call('sadd',orderKey,userId)

-- 发送消息到队列 xadd stream.orders * k1 v1 k2 v2
redis.call('xadd','stream.orders','*','userId',userId,'voucherId',voucherId,'id',orderId)

-- 最后返回0
return 0
```

```java
@Override
public Result seckillVoucher(Long voucherId) {
	long id = redisIdWorker.generateID("order")

    //执行lua脚本
    Long result = stringRedisTemplate
            .execute(defaultRedisScript,
                    //因为lua中没有key参数，所以传递空集合，切记不要传递Null
                    Collections.emptyList(),
                    // 传递vhoucherId
                    voucherId.toString(),
                    // 传递用户id
                    UserHolder.getUser().getId().toString(),
                    // 传递订单id
                    String.valueOf(id));

    //判断result返回值
    if (result != 0) {
        return Result.fail(result == 1 ? "库存不足！" : "不能重复下单！");
    }
    
    return Result.ok(id);

}
```

再对子线程要执行的任务进行修改，不再是读取`JVM`中的`BlockQueue`阻塞队列，而是读取`Stream`消息队列中的消息。

![](G:\Redis实战\assets\使用Stream消息队列完善异步秒杀代码1.png)

![](G:\Redis实战\assets\使用Stream消息队列完善异步秒杀代码2.png)

![](G:\Redis实战\assets\使用Stream消息队列完善异步秒杀代码3.png)