**private关键字是一个权限修饰符，它可以修饰成员变量和成员方法，==被private修饰的成员变量和成员方法只能在本类中访问==。如果需要被其它的类使用要提供对应的get和set方法，既然方法是要对外界提供的，所以方法要用public所修饰。**



```java
public class Student {
    //定义成员变量
    private int age;
    private String name;

    //提供对应的get和set方法给成员变量正确赋值
    public int getAge() {
        //实际上这里省略了this关键字
        return age;
    }

    public void setAge(int age) {
        //局部变量age表示测试类传递过来的数值
        //this.age始终表示成员变量的age
        this.age = age;
    }

    public String getName() {
        //实际上这里省略了this关键字
        return name;
    }

    public void setName(String name) {
        //局部变量name表示测试类传递过来的字符串
        //this.name始终表示成员变量的name
        this.name = name;
    }
}

```

小细节：在`Java` 中**本质上`this` 关键字是 “默认存在” 的**，只要在非静态方法里直接用成员变量名，底层都会默认省略`this.`来指向当前对象中的成员变量。

核心区别只在**是否有重名干扰**：

- 例如上面代码中的 set 方法里，因为参数名和成员变量名重名（`setName(String name)`），默认的`this.`被 “盖住了”，必须手动写`this.name`才能明确指向成员变量，否则会优先用局部参数。
- 而在 get 方法里，没有任何同名的局部变量（参数、方法内变量），所以直接写`return name`，Java 就会自动按 “`this.name`” 去找成员变量，手动写`this.name`反而成了冗余（但合法）。
