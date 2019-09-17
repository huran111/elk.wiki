目录
Elasticsearch常用命令	1

Elasticsearch类型
(1)设置分片副本
PUT /school
{
  "settings": {
    "index":{
      "number_of_shards":5,
      "number_of_replicas":1
    }
  }
}
(2)添加一个类型为student的数据
PUT /school/student/1
{
  "name":"zhangsan",
  "age":25,
  "course":"springboot",
  "study_date":"2007-05-15T20:20:50+0800"
}
PUT /school/student/2/_create
{
  "name":"lisi",
  "age":25,
  "course":"springboot",
  "study_date":"2007-05-15T20:20:50+0800"
}
(3)获取文档指定类型
GET /school/student/1
(4)检查文档是否存
HEAD /school/student/12
(5)获取文档，指定字段，逗号分隔
GET /school/student/1?_source=name,age
(6)更改文档
PUT /school/student/10
{
  "name":"zhangsan",
  "age":25,
  "course":"springboot",
  "study_date":"2007-05-15T20:20:50+0800"
}
(7)更新部分字段
POST /school/student/1/_update
{
  "doc": {
    "age":2323,
    "course":"male"
  }
}

(8)通过脚本更新
POST /school/student/1/_update
{
  "script": {
    "lang": "painless",
    "inline":"ctx._source.age+=1"
  }
}
(9)增加一个文档的字段
POST /school/student/1/_update
{
  "script": {
    "lang": "painless",
    "inline":"ctx._source.address='开封'"
  }
}
(10)移除一个字段
POST /school/student/1/_update
{
  "script":"ctx._source.remove('address')"
}
(11)传递参数
POST  /school/student/1/_update
{
  "script": {
    "lang": "painless",
    "inline":"ctx._source.name=params.name",
    "params": {
      "name":"aaaaa"
    }
  }
}
(12)通过指定版本号进行更新，只更新指定的文档版本号
PUT /school/student/1?version=26&version_type=external
{
  "name":"zha111ngsan222",
  "age":25,
  "course":"springboot",
  "study_date":"2007-05-15T20:20:50+0800"
}
(13)新版本增加update by query ，默认1000条
POST /school/_update_by_query?scroll_size=1000&conflicts=proceed
{
  "script": {
    "lang": "painless",
    "inline":"ctx._source.name6='abc'"
    },
    "query":{
      "term":{
        "name":"lisi"
      }
    }
}







(14)删除文档
注意：删除文档也会增加版本号，好处就是多个分布式节点，保证结果正确性
DELETE /school/student/1
DELETE /school

(15)搜索
//默认返回10条
GET /school/student/_search
//分页查询
//第一页
GET /school/student/_search?size=2
//第二页
GET /school/student/_search?size=2&from=2

(16)轻量搜索
GET /school/student/_search?q=name:zhangsan
GET /school/student/_search?q=springboot

(17)批量获取
#批量获取 
// 1m你秒 
GET /school/_search?scroll=1m
{
  "query": {
    "match_all": {}
  },
  "sort": [
    "_doc"
  ],
  "size": 2
}
GET _search/scroll
{
  "scroll":"1m",
  "scroll_id":"DnF1ZXJ5VGhlbkZldGNoBQAAAAAAAARQFjB5clBWSV9CUk1XbjNsdTN4T0thU2cAAAAAAAAETxYweXJQVklfQlJNV24zbHUzeE9LYVNnAAAAAAAAAQgWWUlHR3BkbjFTV2FMbE9zcTNnM3JsQQAAAAAAAAEJFllJR0dwZG4xU1dhTGxPc3EzZzNybEEAAAAAAAABqRZxR1EyZFZiVVNHUzU5NGp5NG5GLTJ3"
}


(18)查询字段值是否存在
GET /school/_search
{
  "query": {
    "exists": {"field": "name"}
  }
}
GET /school/_search
{
  "query": {
    "bool": {
      "must_not": [
        {
          "exists": {
            "field": "name"
          }
        }
      ]
    }
  }
}

(19)数据映射
静态映射


动态映射

  //文件在写入的时候，检测到该索引中没有字段的映射，动态映射可以根据写入的json类型自动转换该字段的类型，并加入到mapping映射中去。




(20)类型定义属性

(21)Elasticsearch倒排索引

(22)Elasticsearch分词器

(23)Elasticsearch数据类型

String类型
Text,KeyWord
Number类型


Boolean类型


Date类型

IP格式类型


Binary格式


Geo_point格式


Object类型

Nested类型
//不想让lisi也出来就用此类型

内置字段


(24)Elasticsearch元数据


(25)Elasticsearch动态模板



Elasticsearch语法
(1)静态映射
elasticsearch7默认不在支持指定索引类型，默认索引类型是_doc，如果想改变，则配置include_type_name: true 即可(这个没有测试，官方文档说的，无论是否可行，建议不要这么做，因为elasticsearch8后就不在提供该字段)
//elasticsearch6.x不支持多个mapping，7.x移除mapping
PUT /school
{
  "settings": {
    "number_of_shards": 5,
    "number_of_replicas": 1
  },
  "mappings": {
      "properties":{
        "age":{"type":"long"},
        "course":{"type":"text"},
        "name":{"type":"keyword"},
        "study_date":{"type":"date","format":"yyyy-MM-dd"}
      }
  }
}
//日志一个是不对无法写入
PUT /school/student/1
{
  "name":"huran",
  "age":121,
  "course":"elasticsearch",
  "study_date":"2018-02-25 20:21:21"
}
//写入
PUT /school/_doc/1
{
  "id":"1",
  "name":"huran",
  "age":121,
  "course":"elasticsearch",
  "study_date":"2018-02-25"
}
//支持多种格式
PUT /school
{
  "settings": {
    "number_of_shards": 5,
    "number_of_replicas": 1
  },
  "mappings": {
      "properties":{
        "id":{"type": "long"},
        "age":{"type":"long"},
        "course":{"type":"text"},
        "name":{"type":"keyword"},
        "study_date":{"type":"date","format":"yyyy-MM-dd||yyyy-MM-dd HH:mm:ss"}
      }
  }
}
//下面的例子可以在Elasticsearch 5.6或者Elasticsearch6.x中使用。在6.x中，不必指定index.mapping.single_type，因为6.x中是默认开启的。
PUT users
{
  "settings": {
    "index.mapping.single_type": true
  },
  "mappings": {
    "user": {
      "properties": {
        "name": {
          "type": "text"
        },
        "user_name": {
          "type": "keyword"
        },
        "email": {
          "type": "keyword"
        }
      }
    }
  }
}


(2)动态映射
https://www.elastic.co/guide/en/elasticsearch/reference/current/dynamic.html
PUT /school
{
  "mappings": {

      "dynamic":"strict",
      "properties":{
        "age":{"type":"long"},
        "course":{"type":"text"},
        "name":{"type":"keyword"},
        "study_date":{"type":"date","format":"yyyy-MM-dd||yyyy-MM-dd HH:mm:ss"},
        "other":{
          "type":"object",
          "properties":{
            "field01":{"type":"text"}
          },
          "dynamic":true
        }
    }
  }
}
//严格模式下，不允许添加新字段
POST /school/_doc
{
  "name":"aa",
  "sex":23
}
//将dynamic":"strict"改为dynamic":"false"则允许写入，不允许搜索
//将dynamic":"strict"改为dynamic":"true"则允许写入，也会将新的字段加入到mapping中
Mapping一旦创建，不允许修改，但是可以添加新的mapping。
//修改当前索引的字段mapping，增加ignore_above属性，只有keyword有该属性
PUT /school/_mapping
{
  "properties":{
     "name":{
    "type":"keyword",
    "ignore_above":200
  }
  }
}

(3)获取某个索引的mapping信息
GET /school/_mapping
(4)获取某个索引下字段的映射信息
GET /school/_mapping/field/name,course
(5)获取多个索引下的字段的mapping
GET /school,school2/_mapping/field/name
GET /school*/_mapping/field/na*
(6)获取集群内所有mapping信息
GET /_all/_mapping
(7)别名
PUT /school/_alias/school_info
GET /school_info/_mapping
GET /school/_alias
POST /_aliases
{
  "actions": [
    
    {
      "remove": {
        "index": "school",
        "alias": "school_info"
      }
    
    }
  ]
}
(8)Nested类型
PUT /school/class/1
{
  "name":"xxx-class",
  "user":[
    {
      "age":23,
      "name":"huran"
    },{
      "age":22,
      "name":"lisi"
    }
    
    ]
}
//Es里面是这样存储的
{
Users.age:[23,34],
Users.name:[“sdf”,”lisi”]
}

(9)Geo-poing类型
PUT my_index
{
  "mappings": {
      "properties":{
        "location":{
          "type":"geo_point"
        }
      }
    }
}
#lat维度 lon经度
PUT my_index/_doc/1
{
  "text":"geo-point as string",
  "location":"23.23,23.23"
}
#lon经度,lat维度 
PUT my_index/_doc/2
{
   "text":"geo-point as string",
  "location":[23.23,23.22]
}

//距离

//特殊区域


(10)动态模板
(11)分词器
内置标准分词器
#内置标准分词器
POST _analyze
{
  "analyzer": "standard",
  "text": "i am a 中华人民"
}

内置简单分词器
POST _analyze
{
  "analyzer": "simple",
  "text": "i am a 中华人民"
}
内置停止分词器
POST _analyze
{
  "analyzer": "stop",
  "text": "i am a 中华人民"
}
自定义分词器
PUT my_index
{
  "settings": {
    "analysis": {
      "analyzer": {
        "my_costom_analyzer":{
          "type":"custom",
          "tokenizer":"standard",
          "char_filter":["html_strip"],
          "filter":["lowercase","stop"]
        }
      }
    }
  }
}

查看自定义分词器

(12)动态修改索引


(13)全文查询

(14)Querystring语法



(15)Match_all搜索查询








(16)Term精确查询


(17)Range范围查询


(18)Exists查询和missing查询


(19)Prefix前缀查询

(20)Wildcard通配符查询

(21)正则查询


(22)Fuzzy近似匹配

(23)Constant score query组合查询

(24)Bool组合查询


(25)查询与过滤


(26)聚合分析


聚合分桶




指标查询













(27)数据重建

(28)健康监控

(29)集群优化






(30)快照以及恢复

#查看快照

Elasticsearch原理

(1)索引分片
===========================================================================

===========================================================================

============================================================================


==============================================================================


故障：

(2)数据路由

(3)查询与写入过程
写入：

查询：

多文档获取：

Bulk文档批量：

(4)实时索引	

(5)准实时查询




(6)事务日志





(7)索引删除和更新



Logstash












Nginx安裝：https://www.linuxidc.com/Linux/2016-09/134907.htm
