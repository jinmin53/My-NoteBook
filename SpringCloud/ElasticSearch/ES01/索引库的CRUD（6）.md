前言：学会索引库的创建、删除、修改、查询，相当于就是学会了在`Mysql`中表的 `CRUD`。

![](G:\SpringCloud\assets\索引库中Mapping映射属性.png)

补充：如果某个字段的`type`设置为`keyword`，那么该字段就不能进行分词，一般来说文档的id的类型都会设置为`keyword`。

`index` 这个属性，控制的就是：**要不要为这个字段建立倒排索引**。 它的默认值是 `true`，也就是默认该字段会建立倒排索引。

而我们之前讲过，**搜索的底层就是查倒排索引**—— 有倒排索引，才能通过关键词快速定位到文档。

![](G:\SpringCloud\assets\创建索引库及其mapping映射.png)

![](G:\SpringCloud\assets\为索引库添加新的字段.png)

代码示例：

```react
# 新增user索引库
PUT /user
{
  "mappings": {
    "properties": {
      
      "name":{
        "type": "object",
        "properties": {
          "firstName": {
            "type": "keyword"
          },
          "lastName": {
            "type": "keyword"
          }
        }
      },
      
      "info":{
        "type": "text",
        "analyzer": "ik_smart"
      },
      
      "email":{
        "type": "keyword",
        "index": false
      }
      
    }
  }
}

# 查询user索引库
GET /user

# 删除user索引库
DELETE /user


# 为user索引库新增age字段
PUT /user/_mapping
{
  "properties":{
    "age":{
        "type": "byte"
      }
  }
}
```



![](G:\SpringCloud\assets\索引库crud小结.png)

