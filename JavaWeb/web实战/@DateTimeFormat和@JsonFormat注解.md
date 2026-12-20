`@DateTimeFormat`用于指定前端**在URL 上 传递日期时间的格式**，因为Spring 不知道前端用的是什么日期格式（`2011-01-01？01/01/2011？20110101？`），所以需要你用` @DateTimeFormat `告诉它。

```java
// ... existing code ...

    @GetMapping("/emps")
    public Result searchEmp(
            @DateTimeFormat(pattern = "yyyy-MM-dd") LocalDate begin,
            @DateTimeFormat(pattern = "yyyy-MM-dd") LocalDate end) {

// ... existing code ...
    }
```

`@JsonFormat`是指定前端如果以**请求体的方式**进行日期的传递，这个时候用于接收该日期的成员变量需要进行加上该注解才能正常接收

# 常见格式对照

|    前端传的格式     |     pattern 写法      |
| :-----------------: | :-------------------: |
|     2011-01-01      |     "yyyy-MM-dd"      |
|     2011/01/01      |     "yyyy/MM/dd"      |
| 2011-01-01 14:30:00 | "yyyy-MM-dd HH:mm:ss" |

pattern 的格式必须和前端传过来的日期字符串格式完全一致，否则转换会失败。

### 关键小知识点

- `yyyy`：4 位年份
- `MM`：2 位月份
- `dd`：2 位日期
- `HH`：24 小时制小时
- `mm`：分钟
- `ss`：秒

> 分隔符 `-` `/` 必须和传入字符串一模一样，错一个符号就解析报错。