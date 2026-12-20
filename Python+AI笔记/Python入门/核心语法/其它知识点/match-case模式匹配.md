![](G:\Python+AI笔记\assets\match-case模式匹配基础语法.png)

![](G:\Python+AI笔记\assets\match-case模式匹配基础语法小结.png)

# Python match-case：**没有 case 穿透**

> 对比 C 语言 / Java 的 switch： C 语言 switch 如果不写`break`，会发生穿透，执行后面所有 case。 ✅ Python 的`match-case`**默认不会穿透**，只要某一个 case 匹配成功，执行完这个 case 里面代码，**直接跳出整个 match 结构**，不会继续检查下一个 case。

## 示例

```python
num = 2
match num:
    case 1:
        print("匹配1")
    case 2:
        print("匹配2")
    case 3:
        print("匹配3")
```

输出：`匹配2` 匹配成功 case2 之后，**不会跑到 case3**，不存在穿透。

## 那如果想要多个 case 匹配同一个逻辑怎么办？

用 `|` 表示**或**，一个 case 写多个值

```python
num = 2
match num:
    case 1 | 2 | 3:
        print("匹配1或者2或者3")
    case _:
        print("其他")
```

## 补充：守卫 if（你之前学过的）

```python
score = 85
match score:
    case s if s >=90:
        print("优秀")
    case s if s >=60:
        print("及格")
    case _:
        print("不及格")
```

匹配到`>=60`这一条，执行完毕直接结束，不会继续往下走。

## 一句话总结

Python match-case **没有 case 穿透**，匹配成功一个 case 就结束。 C/Java switch 才有穿透，需要 break；Python 不需要写 break。