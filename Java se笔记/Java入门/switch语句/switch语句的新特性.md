==**备注：switch语句的新特性是在JDK 12以后才提出来的，主要就是简化switch语句中case语句体的冗余，使代码更简洁更具备阅读性。**==

------

### 下面是一般情况下switch语句的代码演示：

```java
 switch (1) {
            case 1:
                System.out.println("一");
                break;
            case 2:
                System.out.println("二");
                break;
            case 3:
                System.out.println("三");
                break;
            default:
                System.out.println("没有这个数字");
                break;

        }
```

------

### 下面是通过switch语句新特性改写后的代码演示：

```java
switch (1) {
            case 1 ->{
                System.out.println("一");
            }
                
            case 2 ->{
                System.out.println("二");
            }
                
            case 3 ->{
                System.out.println("三");
            }
                
            default ->{
                System.out.println("没有这个数字");
            }
```

==**解析switch语句的新特性：case和default的 "{}" 大括号就代表break，甚至是如果只有一条需要执行的语句体， "{}" 大括号也可以省略不写。**==

```java
switch (1) {
            case 1 -> System.out.println("一");
            case 2 -> System.out.println("二");
            case 3 -> System.out.println("三");
            default -> System.out.println("没有这个数字");
        }

```

------



------



### 下面是switch语句==其它新特性==的代码演示：

```java
public class Demo {
    public static void main(String[] args) {
        
        //定义变量
        int num = 1;
        //调用下方的method方法
        String s = method(num);
    }
    //通过匹配成功case 1执行语句体"1"，这时候会直接把字符串"1"赋值给str
    public static String method(int number){
        
        String str = switch (number){
            case 1 -> "1";
            case 2 -> "2";
            case 3 -> "3";
            default -> "";
                
        };//这里的分号相当于是String str这个语句的结束
        
        return str;
    }
}
```



### ==需要注意的是不同种类的case不能混合使用（下面是错误示范）：==

```java
switch (1) {
        
            case 1 -> System.out.println("一");
            case 2:
                System.out.println("二");
                break;
            case 3:
                System.out.println("三");
                break;
            default:
                System.out.println("没有这个数字");
                break;

        }
```

**注意：上面这种属于是错误写法，因为case 1使用了新特性，但是其它的case和default语句却没有，导致case之间种类的不同使编译器报错。==在日常开发中建议先把最基础的也就是没有使用新特性的switch语句写出之后后，再用新特性进行修改简化==。**