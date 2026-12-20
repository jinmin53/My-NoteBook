![](G:\Redis实战\assets\优雅的key结构.png)

**Redis 中的 key 和 value 是两个完全独立的 Redis 对象，各自有自己的类型体系和底层编码方式**

### key 的编码规则

Redis 的 key **只能是字符串类型**，不存在其他类型，因此它的编码只在 String 类型的三种内部编码中选择：

- `int`：key 的**内容**可以解析为 64 位整数时使用，如 `set num 123`，此时的`key`采用的是`int`编码。
- `embstr`：key 是普通字符串且长度 ≤ 44 字节时使用
- `raw`：key 字符串长度 > 44 字节时使用

key 的编码只由**自身的内容和长度**决定，和它对应的 value 是数字、字符串、哈希、列表，没有任何关系。

补充：我们可以在`Redis`命令行中执行以下命令来查看当前 key 的数据类型及底层的编码方式：

```sh
-- 设置一个key
set num 123
-- 查看类型，结果为string
type num
-- 查看该key的底层编码，结果为int
object encoding num
```

