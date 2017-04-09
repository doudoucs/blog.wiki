### 一、安装

1、brew install elasticsearch@2.4

2、进入安装目录/usr/local/Cellar/elasticsearch@2.4/2.4.4_1

3、启动 ./bin/elasticsearch

4、新开窗口测试启动是否成功？
curl 'http://localhost:9200/?pretty'



### 二、概念

字段 | 解释| DB对应的解释
--------- | -------------| -------------
Indices | 索引| Databases
Types | 类型| Tables
Documents | 文档| Rows
Fields | 字段| Columns


### 三、创建员工文档

**索引为：megacorp**
**类型为：employee**


1、增加
```
curl -XPUT 'http://localhost:9200/megacorp/employee/1' -d '{"name":"doduou","age":"26"}'

curl -XPUT 'http://localhost:9200/megacorp/employee/2' -d '{"name":"wangjinbiao","age":"30"}'

```

2、单个查看：
```
curl -XGET 'http://localhost:9200/megacorp/employee/1'
```

3、搜索全部员工：
```
curl -XGET 'http://localhost:9200/megacorp/employee/_search'

```

4、带条件搜索
```
参数形式：
curl -XGET 'http://localhost:9200/megacorp/employee/_search?q=name:jiaoyuan'


DSL查询 ： JSON请求体

curl -XGET 'http://localhost:9200/megacorp/employee/_search' -d '{"query":{"match":{"name":"doudou"}}}'

match :  包含doudou的都会出现
match_phrase : 精确搜索

带过滤条件
curl -XGET 'http://localhost:9200/megacorp/employee/_search' -d '{"query":{"filtered":{"filter":{"range":{"age":{"gt" :19}}},"query":{"match":{"name":"jiaoyuan"}}}}}'

{
    "query":{
        "filtered":{
            "filter":{
                "range":{
                    "age":{
                        "gt":20
                    }
                }
            },
            "query":{
                "match":{
                    "name":"jiaoyuan"
                }
            }
        }
    }
}




```






