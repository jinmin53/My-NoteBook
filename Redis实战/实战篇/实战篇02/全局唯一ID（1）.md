![](G:\Redis实战\assets\全局唯一ID生成器的介绍.png)

![](G:\Redis实战\assets\如何生成全局唯一ID.png)

同学们，我们今天学习分布式系统的一个基础核心组件 ——**全局 ID 生成器**。我们先搞清楚它解决了什么问题、为什么分布式系统必须用它，再拆解基于 Redis 的实现方案。

------

### 一、什么是全局唯一 ID

全局唯一 ID，是在**分布式系统环境下**，能够在全集群范围内生成不重复、符合业务要求的唯一标识的工具。

在单体项目、单库单表的时代，我们根本不需要它，直接用数据库的自增主键就足够了：一张表一个自增序列，天然唯一。 但当系统演进到分布式架构、分库分表之后，数据库自增 ID 就失效了。

------

### 二、为什么需要全局唯一 ID

传统数据库自增 ID 在分布式场景下有三个不可解决的问题，这也是全局 ID 诞生的原因。

#### 1. 分库分表后，自增 ID 会重复

当一张表数据量太大，拆分成多个库、多张表之后，每张表各自维护自己的自增主键，不同表的 ID 必然会出现重复。 比如订单表拆成了 10 张分表，每张表都从 1 开始自增，就会出现 10 个 ID 为 1 的订单数据，无法作为全局唯一标识。

#### 2. 多服务实例下，无法统一生成

同一个业务服务部署了多台节点，如果各自生成 ID，同样会出现重复；如果都依赖同一个库的自增 ID，那这个库就会成为整个系统的性能瓶颈，也存在单点故障风险。

#### 3. 纯自增 ID 存在安全风险

连续递增的数字 ID，会泄露业务数据量。 比如订单 ID 是 100、101、102，外部攻击者很容易通过遍历 ID 爬取数据，也能轻易推测出平台的订单总量、日增量等核心业务数据，安全性极差。

正是因为这三个问题，分布式系统必须有一套独立的全局 ID 生成方案，也就是全局 ID 生成器。



代码实现：

```java
@Component
public class RedisIdWorker {

    @Autowired
    private StringRedisTemplate stringRedisTemplate;

    //时间戳左移的位数
    private static final int COUNT_BITS = 32;

    //生成全局唯一id，时间戳（32位） + 序列号（32位）
    public long generateID(String keyPrefix){
        //基于2000年1月1日0时0分时间戳
        long basic = LocalDateTime
                .of(2000, 1, 1, 0, 0, 0)
                .toEpochSecond(ZoneOffset.UTC);

        //获取当前时间戳
        long now = LocalDateTime
                .now()
                .toEpochSecond(ZoneOffset.UTC);

        long currentTimeMillis = now - basic;

        //为了避免使用同一个key，导致redis的自增超过上限（increment自增上限为 2^64）
        //所以采用按天来进行区分
        String format = LocalDateTime.now()
                .format(DateTimeFormatter.ofPattern("yyyy:MM:dd"));

        //通过redis自增策略获取序列号，返回值代表该key自增之后的值
        long increment = stringRedisTemplate
            .opsForValue()
            .increment("incr:" + keyPrefix + ":" + format);

        //实际上当前的currentTimeMillis 时间戳转为二进制为
        // 00000000 00000000 00000000 00000000 01101011 00000000 10010000 00000000
        //因为我们只要将其左移32位，再与转为二进制的increment做或运算，即可完成时间戳（32位） + 序列号（32位）的格式
        return (currentTimeMillis << COUNT_BITS) | increment;

    }

}
```

