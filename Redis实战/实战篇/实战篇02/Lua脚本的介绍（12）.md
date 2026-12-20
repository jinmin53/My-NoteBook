![](G:\Redis实战\assets\Lua脚本的介绍.png)

![](G:\Redis实战\assets\Lua语言编写脚本.png)

![](G:\Redis实战\assets\Lua语言编写脚本2.png)

### 一、Lua 脚本是什么，核心价值是什么

Redis 内置了 Lua 脚本执行能力，允许我们把多条 Redis 命令写在一段脚本里，一次性提交给 Redis 执行。

它最核心的特性就是：**一整段 Lua 脚本在 Redis 中是原子执行的**。 因为 Redis 采用单线程命令处理模型，执行脚本的过程中不会被其他客户端的命令打断，相当于把多条命令打包成了一个 “超级命令”，全程保证原子性。这也是它能解决我们解锁问题的根本原因。

在脚本中，我们通过固定函数调用 Redis 命令：

```lua
redis.call('命令名', 'key参数', '其他参数', ...)
```

举两个最简单的例子：

1. 执行 `SET name jack：`

   ```lua
   redis.call('set', 'name', 'jack')
   ```

2. 先写再读，先 set 再 get，两步合并成一个原子操作：

   ```lua
   redis.call('set', 'name', 'Rose')
   local name = redis.call('get', 'name')
   return name
   ```

------

### 二、Lua 脚本的调用方式：EVAL 命令

脚本写好后，通过 `EVAL` 命令在 Redis 中执行，基本语法：

```lualua
EVAL 脚本内容 key的数量 key1 key2 ... arg1 arg2 ...
```

参数分为两类，脚本内部通过固定数组接收：

- **KEYS 数组**：存放所有操作的 Redis key，下标从 1 开始，比如 `KEYS[1]`
- **ARGV 数组**：存放其他业务参数，比如 `ARGV[1]`

举个参数化的例子，我们想通过参数动态设置 key 和 value：

```lua
EVAL "return redis.call('set', KEYS[1], ARGV[1])" 1 name Rose
```

这里的 `1` 代表有 1 个 key 参数，后面的 `name` 对应 `KEYS[1]`，`Rose` 对应 `ARGV[1]`。（`Lua` 语言中数据的下标是从 **1** 开始。）

> 补充说明：区分 KEYS 和 ARGV 不只是写法规范。在 Redis 集群环境下，节点需要根据 key 计算哈希槽来路由脚本，所有操作的 key 必须都能路由到同一个槽位，因此必须把 key 统一放在 KEYS 参数中。

------

### 三、落地：用 Lua 实现原子解锁

回到我们分布式锁的解锁场景，解锁的业务逻辑是四步：

1. 获取锁中存储的线程标识
2. 判断是否和当前线程标识一致
3. 一致：执行删除，释放锁
4. 不一致：不做任何操作

把这四步逻辑封装进 Lua 脚本，就是标准的原子解锁实现：

```lua
-- KEYS[1]：锁的key
-- ARGV[1]：当前线程的唯一标识
if (redis.call('GET', KEYS[1]) == ARGV[1]) then
    -- 标识一致，是自己加的锁，执行删除
    return redis.call('DEL', KEYS[1])
end
-- 标识不一致，直接返回0，不做操作
return 0
```

#### 为什么它能彻底解决误删问题

整个「读取标识 → 比对判断 → 删除锁」的完整流程，全部在一段 Lua 脚本里完成，由 Redis 单线程原子执行。 执行过程中不会插入任何其他客户端的命令，也就不会出现 “刚判断完、锁就过期、被别人抢走” 的时间窗口。哪怕执行过程中刚好到达过期时间，脚本的执行逻辑也不会被拆分，从根源上消除了极端场景的误删风险。

------

补充：**Redis 的 `EVAL` / `EVALSHA` 命令，只支持执行 Lua 脚本，不支持其他任何编程语言。**

### 为什么只能是 Lua

Redis 服务端**内置了一个轻量的 Lua 解释器**，`EVAL` 命令的设计初衷，就是把用户传入的脚本交给这个内置 Lua 解释器执行。 Redis 没有在服务端集成 JavaScript、Python、Java 等其他语言的运行环境，因此 `EVAL` 只能识别和运行 Lua 语法的脚本。