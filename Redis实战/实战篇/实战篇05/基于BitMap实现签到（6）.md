![](G:\Redis实战\assets\签到功能需求.png)

```java
@Override
public Result sign() {
    //获取到当前用户id，用于区分不同用户有着不同的签到天数
    Long userId = UserHolder.getUser().getId();
    //获取到当前时间的年月
    String format = LocalDateTime.now().format(DateTimeFormatter.ofPattern(":yyyyMM"));
    //拼接key
    String key = RedisConstants.USER_SIGN_KEY + userId + format;
    //获取的是这个月中的第几天，注意这里的天数是从1~31，设置offset时要减1，因为offset是从0开始
    int dayOfMonth = LocalDateTime.now().getDayOfMonth();
    //因为BitMap底层是基于String数据结构实现的，所以要通过opsForValue去实现
    stringRedisTemplate.opsForValue().setBit(key,dayOfMonth - 1,true);
    return Result.ok();

}
```