![](G:\Redis实战\assets\Hash常见命令.png)

同学们，今天我们学习 Redis 的 **Hash（哈希）** 数据类型，以及它的核心命令。Hash 是专门用来存储「对象类数据」的类型，也是业务中非常高频的选型。

------

### 一、Hash 类型基础认知

Hash 类型的 value 不是单一字符串，而是一个 **field-value（字段 - 值）的键值对集合**，你可以把它理解成「小一号的 Redis」，或者对应到 Java 里的 `Map<String, String>` 结构。

和用 String 存 JSON 对象相比，Hash 的核心优势是：**可以对单个字段进行独立的读写、增减操作**，不用把整个对象读出来再整体写回，性能开销更小，原子性也更好。

> 注意：Hash 的 value 只能是字符串，不支持嵌套其他数据类型；过期时间只能作用在整个 key 上，无法给单个 field 设置过期。

------

### 二、Hash 核心命令详解

我们按功能分组来讲解，同时标注课件里提到的「HMSET 已弃用」的注意事项。

#### 第一组：单字段 & 批量写入

##### 1. HSET

**语法**：`HSET key field value [field value ...]` **功能**：向指定的 Hash key 中添加或修改一个或多个字段的值。

- field 不存在：新增该字段
- field 已存在：覆盖修改该字段的值 **返回值**：本次操作**新添加**的字段数量（修改的不计入）

**示例**：

```sh
# 单个字段设置
HSET heima:user:1 name Jack

# 批量设置多个字段（Redis 4.0+ 原生支持）
HSET heima:user:1 name Jack age 21 gender male
```

> ⚠️ 重点说明：课件里标注 HMSET 已弃用，就是因为从 Redis 4.0 开始，`HSET` 本身就支持批量设置多个 field-value，完全替代了 HMSET 的功能。现在生产环境**直接用 HSET 即可**，不要再使用 HMSET。



##### 2. HSETNX

**语法**：`HSETNX key field value` **全称**：HSET if Not eXists **功能**：只有当指定 field 不存在时，才设置该字段的值；如果 field 已存在，则不执行任何操作。 **返回值**：设置成功返回 1，设置失败返回 0 **特点**：原子操作，适合只能初始化一次、不允许被覆盖的字段。

**示例**：

```sh
HSETNX heima:user:1 create_time "2026-10-26"
# 第一次执行成功，第二次执行失败，不会覆盖原有值
```

------



#### 第二组：字段读取命令

##### 1. HGET

**语法**：`HGET key field` **功能**：获取 Hash 中指定字段的值。 **返回值**：字段存在返回对应值；key 或 field 不存在返回 `nil`

**示例**：

```sh
HGET heima:user:1 name   # 返回 "Jack"
HGET heima:user:1 email  # 返回 (nil)
```



##### 2. HMGET

**语法**：`HMGET key field1 field2 ...` **功能**：批量获取 Hash 中多个字段的值，结果按输入顺序返回。 **返回值**：值的列表，不存在的字段返回 `nil`

**示例**：

```sh
HMGET heima:user:1 name age email
# 返回：1) "Jack"  2) "21"  3) (nil)
```

------



#### 第三组：全量查询命令

##### 1. HGETALL

**语法**：`HGETALL key` **功能**：获取该 Hash 中所有的字段和对应的值，返回结果按「字段、值、字段、值...」交替排列。

**示例**：

```sh
HGETALL heima:user:1
# 返回：
# 1) "name"
# 2) "Jack"
# 3) "age"
# 4) "21"
# 5) "gender"
# 6) "male"
```

⚠️ **生产环境注意**：如果 Hash 字段数量非常多（大 key），`HGETALL` 会一次性返回大量数据，阻塞 Redis 主线程。业务中优先按需取字段，避免对大 Hash 直接使用 HGETALL。



##### 2. HKEYS

**语法**：`HKEYS key` **功能**：只获取 Hash 中所有的字段名（field），不返回值。 适合只需要字段列表、不需要值的场景，比 HGETALL 更节省网络开销。



##### 3. HVALS

**语法**：`HVALS key` **功能**：只获取 Hash 中所有的值（value），不返回字段名。

------



#### 第四组：数值运算命令

##### HINCRBY

**语法**：`HINCRBY key field increment` **功能**：给 Hash 中指定的整数字段，增加指定的步长。步长可正可负，传负数等价于自减。

- 如果 field 不存在，会自动初始化为 0，再执行自增
- 如果字段值不是整数，执行报错

**示例**：

```sh
HINCRBY heima:user:1 age 1    # 年龄 +1，返回 22
HINCRBY heima:user:1 age -2   # 年龄 -2，返回 20
```

> 补充：Hash 没有专门的 `HDECRBY` 命令，自减直接传负步长即可。另外还有 `HINCRBYFLOAT` 命令，用于浮点数字段的增减，用法完全一致。

------

### 三、补充：高频实用命令

课件里没提到，但生产环境非常常用的两个命令：

1. **HEXISTS key field** 判断指定字段是否存在，存在返回 1，不存在返回 0。时间复杂度 O (1)，性能很高。
2. **HDEL key field [field ...]** 删除 Hash 中一个或多个指定字段，返回成功删除的字段数量。这是删除对象中个别字段的唯一方式。
3. **HLEN key** 返回 Hash 中字段的总数量。