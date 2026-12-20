出现下面依赖无法下载的原因可能是因为**某次网络不好导致依赖没下完**，磁盘中生成`.lastUpdated`文件，再次重新下载时因为这份文件的存在导致`Maven` 不再重试下载，这时候需要我们手动进行删除。

![](G:\JavaWeb\asset\Maven依赖下载的常见问题.png)

`cmd`命令：`del /s *.lastUpdated`

