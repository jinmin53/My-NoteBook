我用最简单的方式，帮你分清 `HashMap` 和 `LinkedHashMap` 的**核心区别、使用方法和适用场景**，两者 API 几乎完全一致，重点只有「顺序」这一个差异👇

------

## 一、HashMap：最常用的无序 Map

### 1. 核心特点

- 底层：哈希表（数组 + 链表 / 红黑树），查询 / 插入效率极高（时间复杂度 O (1)）
- 顺序：**无序**，遍历顺序和你插入元素的顺序无关
- 键值规则：键唯一，允许存 1 个`null`键、多个`null`值
- 线程安全：线程不安全，多线程场景不建议直接用



### 2. 基本使用（和 Map 接口 API 完全一致）

```java
// 1. 创建HashMap（默认初始容量16，加载因子0.75）
HashMap<String, Integer> hashMap = new HashMap<>();

// 2. 增删改查（和你之前学的Map方法完全相同）
hashMap.put("张三", 18);
hashMap.put("李四", 20);
hashMap.put("王五", 22);
hashMap.put("张三", 25); // 重复键会直接覆盖旧值

System.out.println(hashMap.get("李四")); // 输出：20
hashMap.remove("王五");

// 3. 遍历（三种方式都支持，entrySet最常用）
for (Map.Entry<String, Integer> entry : hashMap.entrySet()) {
    System.out.println(entry.getKey() + " = " + entry.getValue());
}
// 输出顺序示例：张三=25、李四=20（和插入顺序不一致，每次运行可能不同）
```



### 3. 适用场景

绝大多数不需要关注元素顺序的场景，比如：

- 存储键值对数据、做临时缓存、统计数据等，追求效率优先

------

## 二、LinkedHashMap：带顺序的 HashMap

### 1. 核心特点

- 底层：继承`HashMap`，额外加了**双向链表**，专门记录元素的插入顺序
- 顺序：**默认按插入顺序遍历**（你怎么存的，遍历就是什么顺序）
- 键值规则：和`HashMap`完全一致，键唯一，允许`null`键值
- 额外特性：可以设置为「访问顺序」，实现 LRU 缓存逻辑（最近访问的元素排在末尾）



### 2. 基本使用（API 和 HashMap 完全相同，只有遍历顺序不同）

```java
// 1. 创建LinkedHashMap（默认按插入顺序维护）
LinkedHashMap<String, Integer> linkedHashMap = new LinkedHashMap<>();

// 2. 增删改查（和HashMap完全一样，不用学新方法）
linkedHashMap.put("张三", 18);
linkedHashMap.put("李四", 20);
linkedHashMap.put("王五", 22);

// 3. 遍历（顺序和插入顺序完全一致）
for (Map.Entry<String, Integer> entry : linkedHashMap.entrySet()) {
    System.out.println(entry.getKey() + " = " + entry.getValue());
}
// 输出顺序固定：张三=18、李四=20、王五=22（永远和插入顺序一致）
```



### 3. 特殊用法（仅作了解）：按访问顺序排序（LRU 缓存）

LinkedHashMap 可以通过构造方法开启「访问顺序模式」，实现简单的 LRU（最近最少使用）缓存：

```java
// 构造参数：初始容量、加载因子、accessOrder（true=按访问顺序排序）
LinkedHashMap<String, Integer> lruMap = new LinkedHashMap<>(16, 0.75f, true);
lruMap.put("A", 1);
lruMap.put("B", 2);
lruMap.put("C", 3);

lruMap.get("A"); // 访问A，A会被移到链表末尾
System.out.println(lruMap); // 输出：{B=2, C=3, A=1}
```

### 4. 适用场景

- 需要保留元素插入顺序的场景，比如配置读取、日志记录、订单数据存储
- 实现简单的 LRU 缓存，淘汰最近最少使用的数据

------

## 三、两者怎么选？（一句话选对）

|         场景         |    推荐类     |              原因              |
| :------------------: | :-----------: | :----------------------------: |
| 不需要顺序，追求效率 |    HashMap    |      无链表维护，速度更快      |
|   需要保留插入顺序   | LinkedHashMap |     自带双向链表，顺序固定     |
|    实现 LRU 缓存     | LinkedHashMap | 原生支持访问顺序，无需额外实现 |

------

## 四、关键注意点

1. 两者 API 完全相同，切换只需要把`new HashMap<>()`改成`new LinkedHashMap<>()`即可
2. LinkedHashMap 是 HashMap 的子类，除了顺序特性，其他所有规则（如键唯一、null 支持）都和 HashMap 一致
3. 多线程环境下，两者都不安全，建议使用 `ConcurrentHashMap`