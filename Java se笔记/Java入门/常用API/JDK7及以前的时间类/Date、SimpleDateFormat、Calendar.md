# JDK7 时间类完整笔记（含东八区 / 时间戳起点）

# 总览

1. **Date**：表示一个**时间点**，底层是**时间戳（毫秒）**
2. **SimpleDateFormat**：格式化 / 解析时间字符串
3. **Calendar**：对年月日时分秒进行**加减、修改**

------

# 一、Date 类（java.util.Date）

## 1. 作用

表示一个精确的时间瞬间，底层存储的是：

**从 UTC（世界协调时间）1970 年 1 月 1 日 00:00:00 到当前时间的毫秒数**

## 【重点补充：东八区时间起点】

- 全球统一时间戳原点：**UTC 1970-01-01 00:00:00**
- **中国属于东八区（UTC+8）**
- 所以：东八区的 1970 年 1 月 1 日 08:00:00才对应时间戳 0 毫秒，也就是说：

```
new Date(0)
```

在计算机里打印出来，中国时区会显示：

```
Thu Jan 01 08:00:00 CST 1970
```

## 2. 常用构造器

- `new Date()`：获取当前系统时间
- `new Date(long 毫秒值)`：根据时间戳创建 `Date`对象，设置基于时间戳开始，总共过了多少毫秒。

## 3. 常用方法

- `getTime()`：获取从 **UTC 1970-01-01 08:00:00** 开始到现在所耗费的时间，单位是毫秒。
- `setTime()`：设置基于时间戳开始，总共过了多少毫秒。

## 代码示例（含时间戳 0 验证）

```java
import java.util.Date;

public class DateDemo {
    public static void main(String[] args) {
        Date now = new Date();
        System.out.println("当前时间：" + now);

        // 时间戳 0 对应东八区 1970-01-01 08:00:00
        // 传递参数1000，得到的结果就是从时间戳开始经过了1000毫秒之后的时间
        Date zero = new Date(1000L);
        System.out.println("时间戳0：" + zero);

        long time = now.getTime();
        System.out.println("毫秒值：" + time);
    }
}
```



# 二、SimpleDateFormat 类（格式化 + 解析）

## 1. 作用

解决 Date **格式不美观**的问题：

- **格式化**：Date → 好看的字符串（`yyyy-MM-dd HH:mm:ss`）
- **解析**：字符串 → Date 对象

## 2. 核心格式模板（必背）

- `yyyy`：年
- `MM`：月
- `dd`：日
- `HH`：时（24 小时制）
- `mm`：分
- `ss`：秒
- `E`: 星期

## 3. 常用方法

|                   方法                    |             作用              |
| :---------------------------------------: | :---------------------------: |
|              `format(Date)`               |         Date → 字符串         |
|              `parse(String)`              | 字符串 → Date（必须处理异常） |
|        `public SimpleDateFormat()`        |     使用默认格式创建对象      |
| `public SimpleDateFormat(String pattern)` |     使用指定格式创建对象      |

## 4. 代码示例

```java
public class Test {
    public static void main(String[] args) throws ParseException {

        //创建Date对象
        Date d = new Date(0L);

        //创建SimpleDateFormat对象，对Date进行格式化的方式进行打印
        SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
        //打印结果
        System.out.println(sdf.format(d)); //1970-01-01 08:00:00


        //-----------------------------------------------------------

        //定义字符串，调用SimpleDateFormat中的parse方法，将字符串转化为Date对象
        //注意SimpleDateFormat有参构造中的参数格式，必须要和转化的字符串的格式保持一致，不然会报错
        String str = "2004-10-18 15:27:49";
        //调用方法
        Date parse = sdf.parse(str);

        //打印结果
        System.out.println(parse); //Mon Oct 18 15:27:49 CST 2004

    }
}
```

# 三、Calendar 类

## 1. 作用

抽象类，用于**获取、修改、加减年月日时分秒**

## 【补充：Calendar 与时区】

- `Calendar.getInstance()` 默认获取  **当前时区（东八区）** 的日历对象
- 所以获取到的年 / 月 / 日 / 时，直接就是北京时间，不用手动 + 8

## 2. 获取对象

```java
Calendar cal = Calendar.getInstance();
```

## 3. 常用字段

- `Calendar.YEAR` 年
- `Calendar.MONTH` 月（**0~11，要 + 1**）
- `Calendar.DATE` 日
- `Calendar.HOUR` 时
- `Calendar.MINUTE` 分
- `Calendar.SECOND` 秒

## 4. 常用方法

![](G:\Java se笔记\assets\Calendar常用方法.png)

## 代码示例：

```java
import java.util.Calendar;
import java.util.Date;

public class CalendarMethodDemo {
    public static void main(String[] args) {
        // 1. 获取Calendar实例（默认东八区，当前系统时间）
        Calendar cal = Calendar.getInstance();
        System.out.println("初始日历对象（当前时间）：" + cal.getTime());
        System.out.println("----------------------------------------");


        // ==================== 1. getTime()：获取日期对象 ====================
        // 说明：将Calendar对象转为Date对象
        Date dateFromCal = cal.getTime();
        System.out.println("1. getTime()获取的Date对象：" + dateFromCal);


        // ==================== 2. setTime(Date date)：给日历设置日期对象 ====================
        // 说明：用指定的Date对象，修改Calendar的时间
        Date customDate = new Date(1735689600000L); // 2025-01-01 00:00:00 东八区
        cal.setTime(customDate);
        System.out.println("2. setTime()设置后，日历时间：" + cal.getTime());


        // ==================== 3. getTimeInMillis()：拿到时间毫秒值 ====================
        // 说明：获取Calendar对应的时间戳（毫秒），和Date.getTime()等价
        long millis = cal.getTimeInMillis();
        System.out.println("3. getTimeInMillis()获取的时间戳：" + millis);


        // ==================== 4. setTimeInMillis(long millis)：给日历设置时间毫秒值 ====================
        // 说明：用时间戳修改Calendar的时间，呼应你之前关注的「时间戳0」问题
        cal.setTimeInMillis(0); // 时间戳0，东八区对应1970-01-01 08:00:00
        System.out.println("4. setTimeInMillis(0)设置后，日历时间：" + cal.getTime());


        // 重置回当前时间，方便后续演示
        cal = Calendar.getInstance();


        // ==================== 5. get(int field)：取日历中的某个字段信息 ====================
        // 说明：通过Calendar的常量，获取年/月/日/时/分/秒等字段
        int year = cal.get(Calendar.YEAR);
        int month = cal.get(Calendar.MONTH) + 1; // 注意：月份从0开始，必须+1！
        int day = cal.get(Calendar.DATE);
        int hour = cal.get(Calendar.HOUR_OF_DAY); // 24小时制，HOUR是12小时制
        int minute = cal.get(Calendar.MINUTE);
        int second = cal.get(Calendar.SECOND);

 
        System.out.println("5. get()获取的字段信息：");
        System.out.println("   年：" + year);
        System.out.println("   月：" + month);
        System.out.println("   日：" + day);
        System.out.println("   时：" + hour);
        System.out.println("   分：" + minute);
        System.out.println("   秒：" + second);


        // ======== 6. set(int field, int value)：修改日历的某个字段信息 ==========
        // 说明：单独修改某个字段的值，比如修改年份为2030，月份为11（注意：11代表12月）
        cal.set(Calendar.YEAR, 2030);
        cal.set(Calendar.MONTH, 11); // 这里直接传11，代表12月，不用+1
        cal.set(Calendar.DATE, 25);
        System.out.println("6. set()修改后，日历时间：" + cal.getTime());


        // ========= 7. add(int field, int amount)：为某个字段增加/减少指定的值 ===========
        // 说明：amount为正代表增加，为负代表减少，比如：
        // 给日期+10天，月份-2个月
        cal.add(Calendar.DATE, 10);   // 日期+10
        cal.add(Calendar.MONTH, -2);  // 月份-2（12月减2个月=10月）
        System.out.println("7. add()加减后，日历时间：" + cal.getTime());
    }
}
```



------

# 四、关键总结（东八区专用，必记）

1. **时间戳原点统一是 UTC 1970-01-01 00:00:00**
2. **东八区（中国）对应：1970-01-01 08:00:00 = 时间戳 0**
3. `new Date(0)` 在中国输出为 **1970-01-01 08:00:00**
4. `Date / SimpleDateFormat/ Calendar`三者默认都是当前系统时区在中国运行，自动使用东八区，不需要手动 +8 小时
5. 只有在**跨时区、网络传输**时，才需要关心时区问题；日常开发直接用即可

------

# 五、经典坑点（含时区）

1. **月份从 0 开始（0~11）**，获取后必须 +1
2. **时间戳≠北京时间零点**，东八区时间戳 0 是早上 8 点
3. `SimpleDateFormat` 线程不安全
4. `parse` 必须处理 `ParseException`
