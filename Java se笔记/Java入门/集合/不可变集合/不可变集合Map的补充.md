今天我们学习 `Map.copyOf()` 方法。首先纠正一个容易混淆的知识点：**这个方法是 JDK 9 新增，不是 JDK10**，大家做好标记。

## 一、方法作用

当我们已经拥有一个现成的 `Map` 集合，想要快速得到一个**不可变 Map**，就可以使用静态方法 `Map.copyOf()`。

> 一句话概括：接收一个已有 Map，复制里面的数据，生成全新的不可变 Map。

方法定义：

```java
public static <K,V> Map<K,V> copyOf(Map<? extends K,? extends V> map)
```

## 二、逐条讲解核心特性，配合代码演示

### 特性 1：返回的集合是不可变集合

最终得到的 Map**不支持任何修改操作**。

如果调用 `put()`、`remove()`、`clear()` 等修改元素的 API，程序运行时直接抛出 `UnsupportedOperationException`。

演示代码：

```java
// 原始普通Map
Map<String, Integer> origin = new HashMap<>();
origin.put("奶茶", 15);
// 转为不可变Map
Map<String, Integer> immutableMap = Map.copyOf(origin);

immutableMap.put("可乐", 3); // 运行报错！不允许修改
```

### 特性 2：生成独立副本，和原集合互相隔离

`copyOf` 会把原 Map 中的所有键值对复制一份放到新集合。

**后续我们修改原始 Map 的数据，不会影响新生成的不可变 Map，两者相互独立。**

演示代码：

```java
Map<String, Integer> origin = new HashMap<>();
origin.put("奶茶", 15);
Map<String, Integer> immutableMap = Map.copyOf(origin);

// 修改原始集合
origin.put("可乐", 3);
// 打印不可变集合
System.out.println(immutableMap);
```

运行输出：`{奶茶=15}`

大家能看到：原始集合新增的数据，并没有出现在不可变 Map 中。

### 特性 3：两条硬性限制（考试高频考点）

1. 传入的原始 Map 中，**不允许存在 null 键 或者 null 值**。一旦存在，直接抛出 `NullPointerException`；
2. 不能直接给方法传入 `null`。如果参数写 `Map.copyOf(null)`，同样空指针异常。

举个反面例子：

```java
Map<String, Integer> origin = new HashMap<>();
origin.put("奶茶", null);
Map.copyOf(origin); // ❌ 直接抛出空指针异常
```



## 源码简要讲解

```java
static <K, V> Map<K, V> copyOf(Map<? extends K, ? extends V> map) {
    // 判断传入的Map是否是JDK原生不可变Map
    if (map instanceof ImmutableCollections.AbstractImmutableMap) {
        // 情况1：本身就是不可变Map → 直接返回原对象，不重复复制，优化性能
        return (Map<K, V>) map;
    } else {
        // 情况2：普通可变Map
        // 提取所有键值对，将Set集合中的Entry键值对对象转为Entry数组，调用Map.ofEntries生成全新不可变Map
        return (Map<K, V>) Map.ofEntries(map.entrySet().toArray(new Entry[0]));
    }
}
```

## 当然我们也可以用源码的方式去实现（仅作了解）

```java
HashMap<String, String> hm = new HashMap<>();
        hm.put("张三", "南京");
        hm.put("李四", "北京");
        hm.put("王五", "上海");
        hm.put("赵六", "北京");
        hm.put("孙七", "深圳");
        hm.put("周八", "杭州");
        hm.put("吴九", "宁波");
        hm.put("郑十", "苏州");
        hm.put("刘一", "无锡");
        hm.put("陈二", "嘉兴");
        hm.put("aaa", "111");

        //2.利用上面的数据来获取一个不可变的集合

        //获取到所有的键值对对象（Entry对象）
        Set<Map.Entry<String, String>> entries = hm.entrySet();
        //把entries变成一个数组
        Map.Entry[] array = entries.toArray(new Map.Entry[0]);
        //toArray方法在底层会比较集合的长度跟数组的长度两者的大小
        //如果集合的长度 > 数组的长度 ：数据在数组中放不下，此时会根据实际数据的个数，重新创建数组，
//因此new Map.Entry[0]中直接写0表示让虚拟机去帮我们自动计算，或者手动写上数组长度new Map.Entry[hm.size()]
        //如果集合的长度 <= 数组的长度：数据在数组中放的下，此时不会创建新的数组，而是直接用
		
		//获取不可变集合
        Map map = Map.ofEntries(array);
		//尝试修改：会直接报UnsupportedOperationException错误❌
        map.put("dasd", "dasd");
```