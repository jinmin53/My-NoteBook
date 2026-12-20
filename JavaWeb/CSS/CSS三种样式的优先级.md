CSS 三种样式的优先级：**内联（行内样式） > 内部 / 外部（看顺序） > 默认**，且叠加样式时 “后定义的会覆盖先定义的”。这句话很重要，后定义的CSS样式会覆盖先定义的。



```js
/* style.css 外部样式文件 */
.box {
    color: green; /* 颜色设置为绿色 */
}
```

```html
<!-- 场景1：外部样式写在内部样式前面 -->
    <link rel="stylesheet" href="style.css"> <!-- 外部样式：颜色设为green -->
    <style>
        .box {
            color: red; /* 内部样式：颜色设为red，因顺序靠后，覆盖外部的green */
            font-size: 20px;
        }
    </style>

    <!-- 场景2：内部样式写在外部样式前面（注释掉场景1，打开此部分可测试） -->
    <!-- <style>
        .box {
            color: red; /* 内部样式写在前，会被后面的外部样式覆盖 */
            font-size: 20px;
        }
    </style>
    <link rel="stylesheet" href="style.css"> <!-- 外部样式：颜色green生效 --> -->
</head>
<body>
    <!-- 最终颜色由“内部/外部谁在后面”决定 -->
    <div class="box">我是测试文本，当前颜色为红色（场景1效果）</div>
</body>
```

