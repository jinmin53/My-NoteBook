![](G:\Redis实战\assets\基于Redis的分布式锁.png)

补充：在编写代码时，**不建议**将`SETNX lock thread1`和`EXPIRE lock 5`分开书写，这是因为如果这两行代码中间出现了异常，会出现`key`虽进行了设置，但是没有设置过期时间，此时会很容易形成**死锁**，因此需要将其**合并**成一条语句进行书写。



### 明确分布式锁的两种模式

我们先把 PPT 里的概念落地。分布式锁按照获取锁的行为，分为两类：

#### 1. 非阻塞式锁（PPT 当前实现的版本）

- 行为：只尝试抢一次锁，抢到就返回 true，抢不到立刻返回 false，不等待、不重试。
- 对应命令：`SET key value NX EX 10`，执行一次，成功则加锁成功，失败则直接结束。
- 特点：接口响应快，不会让线程挂起等待；但抢不到锁就直接失败，需要业务层自己处理失败逻辑。
- 典型场景：一人一单、秒杀抢券，抢不到锁直接返回 “活动火爆，请稍后再试”，不需要用户排队等待。

#### 2. 阻塞式锁

- 行为：尝试抢锁失败后，不会立刻返回，而是通过循环重试（自旋）的方式持续尝试抢锁，直到拿到锁、或者达到超时时间。
- 特点：最终目标是一定要拿到锁执行业务，线程会阻塞等待；缺点是高并发下大量线程自旋重试，会消耗 CPU 资源。
- 典型场景：必须执行成功的写操作、分布式任务调度，不允许直接失败，必须排队等待执行。

# 代码实现：

```java
//ILock接口
public interface ILock {
    boolean tryLock(long timeout);

    void unlock();
}
```

```java
//ILock接口实现类
public class SimpleRedisLock implements ILock{

    private StringRedisTemplate stringRedisTemplate;
    private String name;
	//这里采用的是构造方法进行注入StringRedisTemplate，如果要使用@AutoWired则需要对
    //该类声明为Bean才可以
    public SimpleRedisLock(StringRedisTemplate stringRedisTemplate, String name) {
        this.stringRedisTemplate = stringRedisTemplate;
        this.name = name;
    }

    private static final String KEY_PREFIX = "lock:";

    @Override
    public boolean tryLock(long timeout) {
        //获取当前线程id
        long threadId = Thread.currentThread().getId();
        Boolean ifAbsent = stringRedisTemplate
                .opsForValue()
                .setIfAbsent(KEY_PREFIX + name, threadId + "", timeout, TimeUnit.SECONDS);

        return BooleanUtil.isTrue(ifAbsent);
    }


    @Override
    public void unlock() {
        //释放锁本质就是删除该key
        stringRedisTemplate.delete(KEY_PREFIX + name);
    }
}
```

```java
@Service
public class VoucherOrderServiceImpl extends ServiceImpl<VoucherOrderMapper, VoucherOrder> implements IVoucherOrderService {
    @Autowired
    private ISeckillVoucherService iSeckillVoucherService;

    @Autowired
    private RedisIdWorker redisIdWorker;

    @Autowired
    private StringRedisTemplate stringRedisTemplate;

    @Override
    public Result seckillVoucher(Long voucherId) {
        //根据id查询秒杀卷的信息
        SeckillVoucher seckillVoucher = iSeckillVoucherService.getById(voucherId);

        //判断秒杀是否开始
        if (seckillVoucher.getBeginTime().isAfter(LocalDateTime.now())) {
            return Result.fail("秒杀尚未开始");
        }

        //判断秒杀是否结束
        if (seckillVoucher.getEndTime().isBefore(LocalDateTime.now())) {
            return Result.fail("秒杀已经结束");
        }
        
        //判断库存
        if (seckillVoucher.getStock() < 1){
            return Result.fail("库存不足！");
        }

        //创建锁对象
        SimpleRedisLock lock = new SimpleRedisLock(stringRedisTemplate,"order" + UserHolder.getUser().getId());
        //获取互斥锁
        boolean tryLock = lock.tryLock(30L);
        if (!tryLock){
            //如果获取失败直接返回错误信息
            return Result.fail("不能重复下单！");
        }

        try {
            //获取到IVoucherOrderService的代理对象
            IVoucherOrderService proxy = (IVoucherOrderService) AopContext.currentProxy();
            return proxy.createVoucherOrder(voucherId);
        } finally {
            //释放锁
            lock.unlock();
        }
    }


    @Transactional
    public Result createVoucherOrder(Long voucherId){
        //一人一单，一张秒杀优惠卷，一人只能抢一张
        UserDTO user = UserHolder.getUser();
        Long count = query().eq("user_id", user.getId())
                .eq("voucher_id", voucherId)
                .count();

        if (count > 0){
            return Result.fail("用户已经购买过一次");
        }

        //扣减库存
        //将新的库存数据写回到数据库
        boolean flag = iSeckillVoucherService
                .update()
                .setSql("stock = stock - 1")
                .gt("stock", 0) //where stock > 0
                .update();

        //创建秒杀券订单
        VoucherOrder voucherOrder = new VoucherOrder();
        //指定订单id
        voucherOrder.setId(redisIdWorker.generateID("order"));
        //指定用户id
        voucherOrder.setUserId(UserHolder.getUser().getId());
        //指定秒杀卷id
        voucherOrder.setVoucherId(voucherId);

        //将订单写入数据库
        this.save(voucherOrder);
        //返回该订单的id
        return Result.ok(voucherOrder.getId());
    }

}
```