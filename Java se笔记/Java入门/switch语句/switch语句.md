![](G:\Java se笔记\assets\switch语句.png)

**default的可以写在switch语句中的任何位置，只不过因为习惯问题我们通常会写在下面。同时default语句甚至可以是省略不写的。**

**case穿透通常发生在执行某个case语句体后没有遇到break导致的，会继续执行下面的case或者default语句，直到遇到break或者是switch语句的 "{}" 大括号才会停止。**