![](G:\Redis实战\assets\UV和PV概念.png)

![](G:\Redis实战\assets\HyperLoglog用法.png)

### 三个核心命令与用法

HLL 的命令都以 `PF` 开头，源自算法的发明人 Philippe Flajolet。

#### 1. PFADD：添加元素

语法：

```
PFADD key element [element ...]
```

作用：向指定 HLL 中添加一个或多个元素，天然支持去重，重复元素不会重复计数。

示例（统计某商品页面的日 UV）：

```
# 3个用户访问页面，全部计入统计
PFADD uv:goods:100:20261205 1001 1002 1003

# 用户1001再次访问，重复添加不会增加计数
PFADD uv:goods:100:20261205 1001
```

#### 2. PFCOUNT：统计去重总数

语法：

```
PFCOUNT key [key ...]
```

作用：返回一个或多个 HLL 的近似去重总数。 如果传入多个 key，Redis 会先在内部完成合并去重，再返回总基数。

示例：

```
# 统计单日UV
PFCOUNT uv:goods:100:20261205

# 统计连续3天的总去重UV（同一用户3天都访问也只算1次）
PFCOUNT uv:goods:100:20261203 uv:goods:100:20261204 uv:goods:100:20261205
```

#### 3. PFMERGE：合并多个 HLL

语法：

```
PFMERGE destkey sourcekey [sourcekey ...]
```

作用：将多个源 HLL 合并为一个新的 HLL 并存入目标 key，合并过程自动去重。 常用来将日 UV 合并为周 UV、月 UV。

示例：

```
# 将一周的日UV合并，得到周度去重UV
PFMERGE uv:goods:100:week49 uv:goods:100:20261201 uv:goods:100:20261202 ... uv:goods:100:20261207

# 查询周UV总数
PFCOUNT uv:goods:100:week49
```