![](G:\苍穹外卖\assets\redis五种数据类型的了解.png)

![redis五种数据类型的特点](G:\苍穹外卖\assets\redis五种数据类型的特点.png)

# Redis 五种 value 数据类型

> 注意：**Redis 中 key 永远是字符串类型**，变化的是 value，**value 分为 5 种类型。**

1. **String（字符串）**

   Redis 最简单的数据类型，value 就是普通字符串。

   类比 Java：`String`。

   可以存普通文本、数字。

   示例：`name: "小明"`

   

2. **Hash（哈希）**

   value 内部再存储一组`field‑value`键值对。

   类比 Java：`HashMap`。

   适合存储对象，可以单独修改对象的某一个字段，不用操作整个对象。

   结构：`user1 → {name:"张三",age:"20"}`

   

3. **List（列表）**

   按照插入顺序保存数据，**允许存放重复元素**。

   类比 Java：`LinkedList`。

   两端增删速度快。

   适用：消息队列、保存最新浏览记录。

   

4. **Set（集合）**

   元素**无序，不允许重复，自动去重**。

   类比 Java：`HashSet`。

   适用：点赞用户集合、好友列表，做去重业务。

   

5. **Sorted Set（zset 有序集合）**

   每个元素绑定一个 score 分数，根据 score 做排序；元素不能重复，分数可以重复。

   类比 Java：`TreeSet`。

   适用：排行榜、热搜榜单。