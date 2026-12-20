![](G:\SpringCloud\assets\部署TC服务.png)

部署TC服务请参考在线讲义： https://b11et3un53m.feishu.cn/wiki/space/7229522334074372099?ccm_open_type=lark_wiki_spaceLink&open_tab_from=wiki_home

注意点：讲义中的`SEATA_IP`需要指定成我们自己的虚拟机`ip`地址。7099是`http`访问端口，8099是各微服务项目连接的端口。

```bash
docker run --name seata \
-p 8099:8099 \
-p 7099:7099 \
-e SEATA_IP=192.168.19.129 \
-v ./seata:/seata-server/resources \
--privileged=true \
--network hm-net \
-d \
seataio/seata-server:1.5.2
```

