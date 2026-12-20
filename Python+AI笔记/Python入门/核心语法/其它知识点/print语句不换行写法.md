# print 不换行

Python 的`print()`中的`end`参数表示这一次输出以什么结束，由于`print()`**默认末尾自带换行**，原理：`print`默认参数`end="\n"`，`\n`就是换行符。

## 写法：修改 end 参数

```python
print(内容, end="")
```

`end=""`代表：输出结束之后，**什么字符都不加，不换行**。

### 示例 1

```python
print("a", end="")
print("b", end="")
# 输出：ab
```

### 示例 2，加个空格隔开（常用）

```python
print("a", end=" ")
print("b")
# 输出：a b
```

> `end=" "` 表示输出完这行，末尾加一个空格，而不是换行。