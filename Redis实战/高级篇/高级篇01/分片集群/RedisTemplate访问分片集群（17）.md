![](G:\Redis实战\assets\RedisTemplate访问分片集群.png)

补充：和配置哨兵不一致仅是在`yaml`文件上，其余的像写请求是由 master 处理，读请求是由从节点处理，根据`key`的有效部分计算出的插槽位置存储在不同的 master 上，再由 master 和其 slave 节点做数据同步。

