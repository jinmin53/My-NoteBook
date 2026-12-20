![](G:\MySQL笔记\assets\XML映射文件的辅助配置.jpg)

我们在前面说过，`XML`映射文件的存放位置必须要和`Mapper`存放的包名位置保持一致，但实际开发中，为了项目结构更清晰，很多人会把所有 XML 文件统一放在`resources/mapper`目录下，这个时候就会破坏了同包名的这个规则，所以我们必须还要去`SpringBoot`项目配置文件`application.properties`中加上`XML`映射文件的位置。至于为什么是这样书写`classpath:mapper/*.xml`，请看下面：



## 一、整体一句话解释

```properties
mybatis.mapper-locations=classpath:mapper/*.xml
```

这是 SpringBoot 整合 MyBatis 时的**路径配置**，作用是：

**告诉 MyBatis：启动时，去项目的资源根目录下的 `mapper` 文件夹里，把所有以 `.xml` 结尾的文件，都当作 Mapper 映射文件扫描加载。**

------

## 二、逐部分拆解

我们从左到右把这句话拆成 4 段，逐个讲清楚：

### 1. `mybatis.mapper-locations`

这是**配置项的名称**，是 SpringBoot 为 MyBatis 提供的自动配置属性，专门用来指定：**你的 Mapper XML 文件存放在哪里**。

MyBatis 默认的 XML 扫描规则是「同包同名」（XML 文件必须和 Mapper 接口在同一个包下），如果你的 XML 文件没有按这个规则放，就必须用这个配置来指定新的扫描路径。

------

### 2. `=` 右边的路径配置

路径部分 `classpath:mapper/*.xml` 由 3 个核心部分组成：

#### ① `classpath:`

这是 SpringBoot 里的**资源路径前缀**，代表「项目运行时的类路径根目录」。

通俗来说：

- ==**你项目里 `src/main/resources` 文件夹下的所有文件，编译后都会被放到 `classpath` 根目录下；**==
- 所以 `classpath:` 就等价于指向 `src/main/resources/` 目录。

#### ② `mapper/`

这是具体的目录路径，代表「`classpath`根目录下的 `mapper` 文件夹」。

对应你项目里的结构，就是 `src/main/resources/mapper/` 这个文件夹，你的所有 Mapper XML 文件都放在这里。

#### ③ `*.xml`

这是**通配符规则**，两个符号的含义：

- `*`：代表「任意文件名」（比如 `UserMapper`、`OrderMapper` 都匹配）；
- `.xml`：代表「文件后缀必须是 `.xml`」。合起来 `*.xml`就是：匹配 `mapper/` 文件夹下所有后缀为 `.xml`的文件，不管文件名是什么，只要是 XML 文件都会被扫描到。

------

## 三、结合项目结构理解

假设项目结构是：

```
src/main/resources/
├── mapper/          # 这里放所有XML文件
│   ├── UserMapper.xml
│   └── OrderMapper.xml
└── application.properties
```

这句配置 `classpath:mapper/*.xml` 就会：

1. 找到 `resources/` 目录（`classpath:` 对应）；
2. 进入 `mapper/` 文件夹；
3. 把里面的 `UserMapper.xml` 和 `OrderMapper.xml` 全部扫描加载，和对应的 Mapper 接口绑定。

------

## 四、为什么必须写这个配置？

如果不写这句配置，MyBatis 会按**默认规则**扫描 XML 文件：

> XML 文件必须和 Mapper 接口「同包同名」，也就是：
>
> - 接口：`com.itheima.mapper.UserMapper`
> - XML：`resources/com/itheima/mapper/UserMapper.xml`

但你把 XML 文件统一放在了 `resources/mapper/` 目录下，和接口不在同一个包路径里，MyBatis 按默认规则是找不到这些 XML 文件的，调用 Mapper 方法时会直接报错：

`Invalid bound statement (not found)`（找不到绑定的 SQL 语句）。

------

## 五、拓展：通配符的其他用法

如果你的 XML 文件是多级目录存放的（比如 `resources/mapper/user/`、`resources/mapper/order/`），可以用更灵活的写法：

```properties
# 扫描mapper目录下所有子目录里的XML文件
mybatis.mapper-locations=classpath:mapper/**/*.xml
```

其中 `**`可以理解是通配符，`**/` 代表「匹配任意多级子目录」，不管 XML 文件藏在 mapper 下的哪个文件夹里，都能被扫描到。

------

## 一句话总结

这句配置就是给 MyBatis 一张「地图」，告诉它：

**别按默认规则找了，直接去 `resources/mapper/` 文件夹里，把所有 `.xml` 文件都带上！**

