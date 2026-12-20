![](G:\Java se笔记\assets\random.png)



```java
import java.util.Random;
public class Test {
    public static void main(String[] args) {
        
        //生成1~100
        Random r = new Random();
        int number = r.nextInt(100) + 1;
        
    }
}
```

解析`r.nextInt`获取随机数的范围，如果只是写成`r.nextInt(100)`，那么获取到的只是 `0~99`这个范围，也就是从0开始到形参减一的这个范围（包头不包尾，包左不包右），这个时候两边同时加一，`0+1` `~` `99+1`就得到了`1~100`。

