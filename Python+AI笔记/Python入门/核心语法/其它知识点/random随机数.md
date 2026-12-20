# Python 生成随机数

想要生成随机数，需要先导入**random 模块**，`import random`

## 常用 3 个函数

1. **random.randint(a,b)**

> 生成 `[a, b]` 之间的**整数**，**包含 a 和 b**

```python
import random
num = random.randint(1,10)
print(num)
# 随机输出 1、2、3……10 其中一个整数
```

1. **random.random()**

> 生成 `[0,1)` 之间的**小数**，大于等于 0，永远小于 1

```python
import random
x = random.random()
print(x)
# 例如 0.2345，0.9123
```

1. **random.randrange(start,end,step)**

> 和 range 规则一样，生成整数，**不包含 end**

```python
import random
num = random.randrange(1,10)
# 随机取 1~9 的整数
```

## 重要前提

必须写 `import random`，放在代码最上方，不导入就会报错。