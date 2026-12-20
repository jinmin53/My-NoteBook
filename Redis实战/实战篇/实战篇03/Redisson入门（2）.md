![](G:\Redis实战\assets\Redisson依赖和配置.png)

![](G:\Redis实战\assets\Redisson入门程序.png)

补充：`tryLock()` 空参调用时，仅尝试一次获取锁，失败不等待、直接返回 false；锁默认带有 30 秒的过期兜底，用于服务异常宕机场景下自动释放锁、避免死锁。
