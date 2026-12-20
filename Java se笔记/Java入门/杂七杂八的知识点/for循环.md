```java
/*for( 初始化语句 ; 条件判断语句 ; 条件控制语句){
	语句体;
}*/

	for(int i = 0 ; i < 5; i++ ){
        System.out,println("HelloWorld");
    }
```

------

```java
public class demo1 {
    public static void main(String[] args) {

        for (int i = 1; i <= 5; i++) {
            int sum = 0;
        }

        int sum = 0;

    }
}
```

解析：每次for循环开始，都会创建一个变量int sum = 0，在每次for循环的结束时变量sum就会从内存中消失，这里的for循环了5次，因此变量sum也因此创建了5次和在内存中消失了5次。那么在for语句整体结束后，我又创建了一个变量int sum = 0，这是没任何问题的，因为for循环中的sum早就在内存中消失了。

 细节：不仅for循环，像if、while、do...while这类有大括号的亦是如此，变量的使用范围永远不会超过
它们的大括号，例如在 if 语句创建了一个变量，这个变量会随着 if 语句的结束而内存中消失。
