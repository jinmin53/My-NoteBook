![](G:\SpringCloud\assets\基于Java代码创建索引库.png)

![](G:\SpringCloud\assets\基于Java代码查询、删除索引库.png)

```java
public class ESTest {

    private RestHighLevelClient restHighLevelClient;

    private static final String MAPPING_TEMPLATE = "{\n" +
            "  \"mappings\": {\n" +
            "    \"properties\": {\n" +
            "      \"id\": {\n" +
            "        \"type\": \"keyword\"\n" +
            "      },\n" +
            "      \"name\": {\n" +
            "        \"type\": \"text\",\n" +
            "        \"analyzer\": \"ik_smart\"\n" +
            "      },\n" +
            "      \"price\": {\n" +
            "        \"type\": \"integer\"\n" +
            "      },\n" +
            "      \"image\": {\n" +
            "        \"type\": \"keyword\",\n" +
            "        \"index\": false\n" +
            "      },\n" +
            "      \"category\": {\n" +
            "        \"type\": \"keyword\"\n" +
            "      },\n" +
            "      \"brand\": {\n" +
            "        \"type\": \"keyword\"\n" +
            "      },\n" +
            "      \"sold\": {\n" +
            "        \"type\": \"integer\"\n" +
            "      },\n" +
            "      \"commentCount\": {\n" +
            "        \"type\": \"integer\",\n" +
            "        \"index\": false\n" +
            "      },\n" +
            "      \"isAD\": {\n" +
            "        \"type\": \"boolean\"\n" +
            "      },\n" +
            "      \"updateTime\": {\n" +
            "        \"type\": \"date\"\n" +
            "      }\n" +
            "    }\n" +
            "  }\n" +
            "}";

    //初始化，指定es的地址
    @BeforeEach
    public void init() {
        restHighLevelClient = new RestHighLevelClient(RestClient.builder(
                HttpHost.create("http://192.168.19.129:9200")
        ));
    }

    //测试连接
    @Test
    public void testConnect() {
        System.out.println(restHighLevelClient);
    }

    //创建items索引库
    @Test
    void testCreateIndex() throws IOException {
        //创建请求对象
        CreateIndexRequest request = new CreateIndexRequest("items");
        //准备请求参数
        request.source(MAPPING_TEMPLATE, XContentType.JSON);
        //发起请求
        restHighLevelClient.indices().create(request, RequestOptions.DEFAULT);
    }

    //查询items索引库
    @Test
    void testGetIndex() throws IOException {
        //创建请求对象
        GetIndexRequest request = new GetIndexRequest("items");
        //发起请求
     boolean exists = restHighLevelClient.indices().exists(request, RequestOptions.DEFAULT);
        System.out.println("exists = " + exists);
    }

    //删除items索引库
    @Test
    void testDelIndex() throws IOException {
        //创建请求对象
        DeleteIndexRequest request = new DeleteIndexRequest("items");
        //发起请求
        restHighLevelClient.indices().delete(request,RequestOptions.DEFAULT);
    }

    //释放资源
    @AfterEach
    public void release() throws IOException {
        if (restHighLevelClient != null) {
            restHighLevelClient.close();
        }
    }

}
```


