![](G:\苍穹外卖\assets\@CachePut注解的详细使用说明1.png)

![@CachePut注解的详细使用说明2](G:\苍穹外卖\assets\@CachePut注解的详细使用说明2.png)

# @CachePut 完整讲解（基于你截图里的代码和 Redis 运行结果）

## 1. @CachePut 作用

`@CachePut` 用于**更新 / 新增缓存**。 核心特点：**目标业务方法一定会执行，不会跳过**。等业务方法执行完成之后，把**方法的返回值**存入缓存。

```java
@PostMapping
@CachePut(cacheNames = "userCache",key = "#user.id")
public User save(@RequestBody User user){
    userMapper.insert(user);
    return user;
}
```

Redis 运行结果截图：`userCache::1`，这里的`userCache::1`这一个整体就代表了一个key，而这个key所存储对应的value值就是该方法的返回值（user对象）。

## 2. 完整执行时序（重点！）

1. 请求进来，封装 User 对象，此时`user.id = null`，进入 save 方法。
2. 执行`userMapper.insert(user)`，**MyBatis 开启主键回填**：插入数据库之后，自动把数据库自增 id 回填到当前这个 user 对象（是同一个内存对象，不是新对象），`user.id`变成 1。
3. `return user`，把已经回填 id 的 user 对象返回。
4. ✅ **业务方法全部执行完毕，才会解析 SpEL 表达式计算 key** 表达式`#user.id`中的`#user`代表方法入参 user 对象，此时这个对象 id 已经是 1，解析得到 key 值为`1`。
5. Spring Cache 拼接缓存 key：`cacheNames::key` → `userCache::1`，把返回的 user 对象存入 Redis。

> 对应截图里 Redis 看到的 `userCache::1`。

## 3. 截图中其他几种等价 key 写法（全部写在 @CachePut 上）

```java
// 写法1：#result.id 读取【方法返回对象】的id
@CachePut(cacheNames = "userCache",key = "#result.id")

//写法2：#p0.id / #a0.id，p0/a0代表方法第0个参数（第一个参数user）
@CachePut(cacheNames = "userCache",key = "#p0.id")
@CachePut(cacheNames = "userCache",key = "#a0.id")

//写法3：#root.args[0].id，root.args是参数数组，[0]取第一个参数user
@CachePut(cacheNames = "userCache",key = "#root.args[0].id")
```

在当前代码 `return user;`（返回入参本身对象）场景下，**上面全部写法效果完全一样**。

### #user.id 和 #result.id 的区别

只有当方法**返回全新对象**的时候，二者才有差异：

```java
public User save(User user){
    userMapper.insert(user);
    User newUser = new User();
    newUser.setId(999);
    return newUser; //返回新对象，不是原来入参user
}
```

- `#user.id`：读取**入参 user 对象**的 id（数据库回填的 id）
- `#result.id`：读取**返回的 newUser 对象**的 id（999）

👉 开发规范推荐优先写`#result.id`，兼容性更强。就算以后修改代码返回新对象，key 依旧读取返回结果的 id，不会出错。

## 4. 容易踩的坑

如果**没有开启 MyBatis 主键回填**： insert 执行之后，入参 user 的 id 依旧是 null。等到方法执行完毕解析`#user.id`，拿到 null，最终缓存 key 变成`userCache::null`。

> 你老师的例子能成功拿到`userCache::1`，前提就是 MyBatis 开启主键回填，把数据库生成的 id 写回到入参 user 对象。

## 5. 对比 @Cacheable（面试必考点）

1. `@Cacheable`：**方法执行之前就解析 key，先查缓存**。缓存命中，直接跳过业务方法。**不能使用 #result**（方法还没执行，没有返回值）。
2. `@CachePut`：**方法执行结束之后才解析 key**，业务方法必定执行。**支持 #result**。