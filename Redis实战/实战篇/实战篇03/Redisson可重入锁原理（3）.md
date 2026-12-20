![](G:\Redis实战\assets\Redisson可重入锁的原理.png)

补充：`tryLock()` 空参调用时会触发**看门狗机制**，仅尝试一次获取锁，失败不等待、直接返回 false；锁默认带有 30 秒的过期兜底，用于服务异常宕机场景下自动释放锁、避免死锁。

![](G:\Redis实战\assets\Redisson可重入锁的原理（lua获取锁脚本）.png)

![Redisson可重入锁的原理（lua释放锁脚本）](G:\Redis实战\assets\Redisson可重入锁的原理（lua释放锁脚本）.png)

