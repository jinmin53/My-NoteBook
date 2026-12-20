![](G:\JavaWeb\asset\CSS颜色样式控制.png)

下面是代码演示：

```html
<head>
 <style>
		span{
			/* 关键字来表示颜色 */
			/* color: gray; */

			/* RGB表示法 */
			/* color: rgb(255, 0, 0); */

			/* RGBA表示法 最后一位如果是1表示不透明，0则是完全透明（几乎看不见）*/
			/* color: rgba(255, 0, 0, 0.2); */

			/* 十六进制表示法 */
			/* color: #bfbfbf; */

		}
 </style>
</head>
```

**细节：十六进制表示法在某些情况下可以简写，例如当前表示的颜色是 #f f f f f f ，当某一位颜色下的两位数是一样的便可进行简写，所以 #f f f f f f 可以简写为 # f f f 以及像 #0 0 b f a b 可以简写为 # 0 b f a b。**