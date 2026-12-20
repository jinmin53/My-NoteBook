![](G:\SpringCloud\assets\基于Java代码新增文档.png)

ID 已存在则**覆盖原文档**（相当于全量更新），不存在则新增文档。

代码演示：

```java
//传递Local参数激活application-local.yaml
@SpringBootTest(properties = "spring.profiles.active=local")
public class ESDocumentTest {

    private RestHighLevelClient restHighLevelClient;

    @Autowired
    private IItemService iItemService;

    //初始化，指定es的地址
    @BeforeEach
    public void init() {
        restHighLevelClient = new RestHighLevelClient(RestClient.builder(
                HttpHost.create("http://192.168.19.129:9200")
        ));
    }

    //基于items索引库创建id为1的文档
    @Test
    void testIndexDoc() throws IOException{
        //查询数据库返回任意一条商品信息，并将其作为文档信息存入
        //文档id的值就是商品item的id
        Item item = iItemService.getById(584382L);
        //将item对象转为ItemDoc
        ItemDoc itemDoc = BeanUtil.copyProperties(item, ItemDoc.class);

        //创建请求对象
        IndexRequest request = new IndexRequest("items").id(itemDoc.getId());
        //准备请求参数，将对象转为JSON格式
        request.source(JSONUtil.toJsonStr(itemDoc), XContentType.JSON);
        //发起请求
        restHighLevelClient.index(request, RequestOptions.DEFAULT);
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

![](G:\SpringCloud\assets\基于Java代码局部更新文档.png)

![](G:\SpringCloud\assets\基于Java代码删除文档.png)

![](G:\SpringCloud\assets\基于Java代码查询文档.png)

