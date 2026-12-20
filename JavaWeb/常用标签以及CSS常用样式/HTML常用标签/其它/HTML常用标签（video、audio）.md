**下面是video标签使用的代码示例：**

```html
<body>
    <!-- video标签的属性
		src：视频的路径
		controls：表示在网页中，视频的播放控件（如进度条、暂停播放键、音量大小的控制）
		autoplay：表示在打开网页时，视频将会自动播放
		width和height：
				1.指定视频的宽度和高度，单位为px（像素）或者是百分比%（占父容器高度或是宽度的百分					比），把body理解为是装载着video标签的一个父容器，此时我把width属性值设置成"80%"，				  就意味着video中的视频会占该容器宽度的80%。

				2.（如果不对width和height进行设置，HTML会采取默认的比例对视频进行设置）	

				3.（设置建议：width和height我们通常只设置其中一个即可，另一个会等比例缩放）-->
    
	<video src="video/news.mp4" controls autoplay width="700"></video>
    
    
</body>
```



**下面是audio标签使用的代码示例：**

```html
<body>
    <!-- audio标签的属性
		src：音频的路径
		controls：表示在网页中，该音频的播放控件（如进度条、暂停播放键、音量大小的控制）
		autoplay：表示在打开网页时，音频将会自动播放 -->
    
	<!-- 导入音频 -->
	 <audio src="audio/news.mp3" controls></audio>
    
    
</body>
```

