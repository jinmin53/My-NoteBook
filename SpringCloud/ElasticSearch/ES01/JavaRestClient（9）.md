前言：除了基于`Kibana`的`Devtool`工具来去生成索引库和添加文档之外，es也为我们提供了基于java代码的方式来操作。

![](G:\SpringCloud\assets\JavaRestClient的介绍.png)

![](G:\SpringCloud\assets\RestHighLevelClient客户端初始化.png)

```java
public class ESTest {

    private RestHighLevelClient restHighLevelClient;

    //初始化，指定es的地址
    @BeforeEach
    public void init(){
        restHighLevelClient = new RestHighLevelClient(RestClient.builder(
                HttpHost.create("http://192.168.19.129:9200")
        ));
    }

    //测试连接
    @Test
    public void testConnect(){
        System.out.println(restHighLevelClient);
    }

    //释放资源
    @AfterEach
    public void release() throws IOException {
        if (restHighLevelClient != null){
            restHighLevelClient.close();
        }
    }

}
```

