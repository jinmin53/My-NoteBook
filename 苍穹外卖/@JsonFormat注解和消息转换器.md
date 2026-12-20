![使用消息转换器来统一日期类型](G:\苍穹外卖\assets\使用消息转换器来统一日期类型.png)

# @JsonFormat 注解

> 

## 作用

当 SpringMVC 把 Java 实体对象**序列化为 JSON 返回给前端**时，对日期时间字段做格式化输出。

### 不加注解的现象（LocalDateTime）

```java
private LocalDateTime updateTime;
```

返回给前端 JSON 是数组格式：

```json
"updateTime":[2026,9,6,20,10,20]
```

前端拿到数组，处理展示很麻烦。

### 加上注解

```java
@JsonFormat(pattern = "yyyy‑MM‑dd HH:mm:ss", timezone = "GMT+8")
private LocalDateTime updateTime;
```

返回 JSON 直接输出格式化字符串：

```json
"updateTime":"2026‑09‑06 20:10:20"
```

前端直接拿到可读时间字符串。

- `pattern`：指定输出的日期时间格式模板
- `timezone = "GMT+8"`：**非常重要**，指定东八区，不写会出现时间相差 8 小时的 bug。

## 特点：局部生效

`@JsonFormat`加在哪个字段上，就只格式化**这一个字段**。

- ✅优点：灵活。不同时间字段，可以设置不一样的日期格式。
- ❌缺点：项目有很多实体类都有`LocalDateTime`时间字段，每个字段都要写一遍注解，大量重复代码。

## 和方式二【全局消息转换器】对比

|   @JsonFormat（方式一）    |  extendMessageConverters 全局转换器（方式二）   |
| :------------------------: | :---------------------------------------------: |
|  **局部**，作用于单个字段  | **全局**，整个项目所有 LocalDateTime 统一格式化 |
|      写在实体类属性上      |        写在`WebMvcConfiguration`配置类中        |
| 多处时间字段需要重复写注解 |       写一次配置，全部生效，消除重复代码        |

> 苍穹外卖项目用的是**第二种全局方案**。
>
> `converters.add(0, converter);` `converters`是一个`List`集合，那么在这个集合中还有别的一些消息转换器，设置为索引 0 代表把我们自定义转换器放到列表最开头，优先使用我们自己的转换器，覆盖 SpringMVC 默认转换器。

## 重要区分两个容易混淆注解

1. `@JsonFormat`：**出参**，后端按照其日期格式返回 JSON 给前端，对象转 JSON 序列化。
2. `@DateTimeFormat`：**入参**，要求前端按照指定日期格式来传递日期并发起请求

> 注意：`@JsonFormat`只控制 JSON 输出，**不会改变数据库存取的数据**。数据库 datetime 不受这个注解影响。

## 补充全局转换器简要代码

```java
@Override
protected void extendMessageConverters(List<HttpMessageConverter<?>> converters) {
    log.info("扩展消息转换器");
 		//创建消息转换器对象
  MappingJackson2HttpMessageConverter converter = new MappingJackson2HttpMessageConverter();
        //为消息转换器设置一个对象转换器，用户把Java对象序列化为统一格式的json数据
        converter.setObjectMapper(new JacksonObjectMapper());
        //覆盖原来SpringMVC的消息转换器，优先使用我们自己定义的消息转换器
        converters.add(0,converter);
}
```

`JacksonObjectMapper`里面提前统一写好`LocalDateTime`、`LocalDate`序列化与反序列化规则，项目所有时间统一格式。下面是`JacksonObjectMapper`代码：

```java
package com.sky.json;

import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.module.SimpleModule;
import com.fasterxml.jackson.datatype.jsr310.deser.LocalDateDeserializer;
import com.fasterxml.jackson.datatype.jsr310.deser.LocalDateTimeDeserializer;
import com.fasterxml.jackson.datatype.jsr310.deser.LocalTimeDeserializer;
import com.fasterxml.jackson.datatype.jsr310.ser.LocalDateSerializer;
import com.fasterxml.jackson.datatype.jsr310.ser.LocalDateTimeSerializer;
import com.fasterxml.jackson.datatype.jsr310.ser.LocalTimeSerializer;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.LocalTime;
import java.time.format.DateTimeFormatter;

import static com.fasterxml.jackson.databind.DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES;

/**
 * 对象映射器:基于jackson将Java对象转为json，或者将json转为Java对象
 * 将JSON解析为Java对象的过程称为 [从JSON反序列化Java对象]
 * 从Java对象生成JSON的过程称为 [序列化Java对象到JSON]
 */
public class JacksonObjectMapper extends ObjectMapper {

    public static final String DEFAULT_DATE_FORMAT = "yyyy-MM-dd";
    public static final String DEFAULT_DATE_TIME_FORMAT = "yyyy-MM-dd HH:mm:ss";
    public static final String DEFAULT_DATE_TIME_FORMAT = "yyyy-MM-dd HH:mm";
    public static final String DEFAULT_TIME_FORMAT = "HH:mm:ss";

    public JacksonObjectMapper() {
        super();
        //收到未知属性时不报异常
        this.configure(FAIL_ON_UNKNOWN_PROPERTIES, false);

        //反序列化时，属性不存在的兼容处理
        this.getDeserializationConfig().withoutFeatures(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);
		//对LocalDateTime这种时间格式设置了反序列化器和序列化器
        SimpleModule simpleModule = new SimpleModule()
                .addDeserializer(LocalDateTime.class, new LocalDateTimeDeserializer(DateTimeFormatter.ofPattern(DEFAULT_DATE_TIME_FORMAT)))
                .addDeserializer(LocalDate.class, new LocalDateDeserializer(DateTimeFormatter.ofPattern(DEFAULT_DATE_FORMAT)))
                .addDeserializer(LocalTime.class, new LocalTimeDeserializer(DateTimeFormatter.ofPattern(DEFAULT_TIME_FORMAT)))
                .addSerializer(LocalDateTime.class, new LocalDateTimeSerializer(DateTimeFormatter.ofPattern(DEFAULT_DATE_TIME_FORMAT)))
                .addSerializer(LocalDate.class, new LocalDateSerializer(DateTimeFormatter.ofPattern(DEFAULT_DATE_FORMAT)))
                .addSerializer(LocalTime.class, new LocalTimeSerializer(DateTimeFormatter.ofPattern(DEFAULT_TIME_FORMAT)));

        //注册功能模块 例如，可以添加自定义序列化器和反序列化器
        this.registerModule(simpleModule);
    }
}

```



### 面试小问答

问：如果既有全局消息转换器，又在字段上加了`@JsonFormat`，听谁的？

答：**局部注解优先级更高**，会覆盖全局的格式化规则。

![](G:\苍穹外卖\assets\JSONObject补充1.png)

![](G:\苍穹外卖\assets\JSONObject补充2.png)