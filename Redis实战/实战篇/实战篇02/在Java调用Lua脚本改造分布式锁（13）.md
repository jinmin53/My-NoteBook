![](G:\Redis实战\assets\RedisScript的execute方法.png)

代码实现（只需要编写一个lua脚本，以及修改释放锁的逻辑）：

```lua
-- unlock.lua脚本文件
-- 判断当前的线程标识是否正确
if (redis.call('get', KEYS[1]) == ARGV[1]) then
    -- 相等时才能删除锁，删除成功返回1
    return redis.call('del', KEYS[1])
end
-- 删除失败返回0
return 0
```

```java
public interface ILock {
    boolean tryLock(long timeout);

    void unlock();
}
```



```java
public class SimpleRedisLock implements ILock{

    private StringRedisTemplate stringRedisTemplate;
    private String name;

    public SimpleRedisLock(StringRedisTemplate stringRedisTemplate, String name) {
        this.stringRedisTemplate = stringRedisTemplate;
        this.name = name;
    }

    private static final String KEY_PREFIX = "lock:";
    private static final String ID_PREFIX = UUID.randomUUID().toString(true);

    //DefaultRedisScript是RedisScript的实现类
    //泛型为Long代表lua脚本的返回值类型
    private static final DefaultRedisScript<Long> defaultRedisScript;

    // 提前读取lua脚本文件
    static {
        defaultRedisScript = new DefaultRedisScript<>();
        //去类路径下读取unlock.lua脚本文件
        defaultRedisScript.setLocation(new ClassPathResource("unlock.lua"));
        //设置lua脚本返回值类型
        defaultRedisScript.setResultType(Long.class);
    }


    @Override
    public boolean tryLock(long timeout) {
        //获取当前线程id
        String threadId = ID_PREFIX + "-" + Thread.currentThread().getId();
        Boolean ifAbsent = stringRedisTemplate
                .opsForValue()
                .setIfAbsent(KEY_PREFIX + name, threadId, timeout, TimeUnit.SECONDS);

        return BooleanUtil.isTrue(ifAbsent);
    }


    @Override
    public void unlock() {
        //实际上lua脚本的返回值可以不用管，锁要么就删除成功，要么就不用进行删除操作
        stringRedisTemplate
                .execute(defaultRedisScript,
                        Collections.singletonList(KEY_PREFIX + name),
                        ID_PREFIX + "-" + Thread.currentThread().getId());

    }
}
```

![](G:\Redis实战\assets\Redis分布式锁的总结.png)