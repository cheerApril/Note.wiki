官方的安装的教程文档:https://docs.mongodb.com/manual/tutorial/install-mongodb-on-red-hat/
安装完之后要启动一下mongoDB的服务：
1. You can start the mongod process by issuing the following command:
sudo systemctl start mongod \n
2.As needed, you can stop the mongod process by issuing the following command:\n
sudo systemctl stop mongod \n
3.You can restart the mongod process by issuing the following command:\n
sudo systemctl restart mongod\n
4.Start a mongo shell on the same host machine as the mongod. You can run the mongo shell without any command-line options to connect to a mongod that is running on your localhost with default port 27017\n
mongo\n
注意：MongoDB only supports the 64-bit versions of these platforms.
// 关闭自动更新，但是我是自己模拟器玩的就无所谓了
You can specify any available version of MongoDB. However yum upgrades the packages when a newer version becomes available. To prevent unintended upgrades, pin the package. To pin a package, add the following exclude directive to your /etc/yum.conf file:
exclude=mongodb-org,mongodb-org-server,mongodb-org-shell,mongodb-org-mongos,mongodb-org-tools

基本概念:
数据库，集合和文档:
MongoDB把数据存储在文档中，数据可以以JSOn（javaScript Object Notation）格式输出。
MongoDB以一种方式来分类文档，这与关系型数据库RDBMS中的表类似。在MongoDb数据库中，我们称之为集合。
为什么MongoDB有数据库和集合？答案取决于MongoDB如何在磁盘上写数据。数据库中所有的集合都分组在相同的文件中，所以从内存的角度来说，这是合理的，保证相关的结合在同一个库里。

Mongo Shell: （最基本的操作数据库的语句）
showdbs： 列出所有的数据库
use dbname: 使用dbname的数据库, 如果使用的dbname的数据库不存在，当插入第一条文档数据的时候数据库就会第一次创建
1.插入与查询：
db.users.insert({username: "cheer"}) -- 如果集合不存在，它同样也会在第一次创建中自动生成集合
show collections： 列出当前数据库里面所有的集合
db.users.find() 👍 列出当前数据库当前集合的所有文档数据
> db.users.find({userName: "cheer"}) 👍 查询userName为"cheer"在当前数据库集合为users的文档
> db.users.find({$and:[{userName: "dog"}, {num:1}]}) 等价于 > db.users.find({userName: "dog", num : 1}) 与查询
> db.users.find({$or:[{"userName": "cheer", userName: "dog"}]}) 或查询
2. 更新文档
官方的安装的教程文档:https://docs.mongodb.com/manual/tutorial/install-mongodb-on-red-hat/
安装完之后要启动一下mongoDB的服务：
1. You can start the mongod process by issuing the following command:
sudo systemctl start mongod \n
2.As needed, you can stop the mongod process by issuing the following command:\n
sudo systemctl stop mongod \n
3.You can restart the mongod process by issuing the following command:\n
sudo systemctl restart mongod\n
4.Start a mongo shell on the same host machine as the mongod. You can run the mongo shell without any command-line options to connect to a mongod that is running on your localhost with default port 27017\n
mongo\n
注意：MongoDB only supports the 64-bit versions of these platforms.
// 关闭自动更新，但是我是自己模拟器玩的就无所谓了
You can specify any available version of MongoDB. However yum upgrades the packages when a newer version becomes available. To prevent unintended upgrades, pin the package. To pin a package, add the following exclude directive to your /etc/yum.conf file:
exclude=mongodb-org,mongodb-org-server,mongodb-org-shell,mongodb-org-mongos,mongodb-org-tools

基本概念:
数据库，集合和文档:
MongoDB把数据存储在文档中，数据可以以JSOn（javaScript Object Notation）格式输出。
MongoDB以一种方式来分类文档，这与关系型数据库RDBMS中的表类似。在MongoDb数据库中，我们称之为集合。
为什么MongoDB有数据库和集合？答案取决于MongoDB如何在磁盘上写数据。数据库中所有的集合都分组在相同的文件中，所以从内存的角度来说，这是合理的，保证相关的结合在同一个库里。

Mongo Shell: （最基本的操作数据库的语句）
showdbs： 列出所有的数据库
use dbname: 使用dbname的数据库, 如果使用的dbname的数据库不存在，当插入第一条文档数据的时候数据库就会第一次创建
1.插入与查询：
db.users.insert({username: "cheer"}) -- 如果集合不存在，它同样也会在第一次创建中自动生成集合
show collections： 列出当前数据库里面所有的集合
db.users.find() 👍 列出当前数据库当前集合的20个文档数据（大概20 具体的有待验证）
> db.users.find({userName: "cheer"}) 👍 查询userName为"cheer"在当前数据库集合为users的文档
> db.users.find({$and:[{userName: "dog"}, {num:1}]}) 等价于 > db.users.find({userName: "dog", num : 1}) 与查询
> db.users.find({$or:[{"userName": "cheer", userName: "dog"}]}) 或查询
2. 更新文档
> db.users.update({userName: "cheer"}, {$set: { num: 2}}) 更新单个字段
> db.users.update({userName: "linke"}, {nickName: "linke"}) 会根据第二个参数的值替换文档的内容
> db.users.update({nickName: "linke"}, {$unset: {nickName: 1}}) 删除某个字段
> db.users.update({name: "linke"}, {$set: {hobby:["coding", "game"]}}) 更新比较复杂的数据
> db.users.find().pretty() 严格来说find()命令文档返回一个cursor光标。因此，要访问文档，就需要迭代光标。find()命令自动返回20个文档--如果可用就会迭代光标20次
我们是怎样通过find操作附加pretty操作来获取从服务器端返回的良好格式的结构，严格来说，pretty()实际上就是cursor.pretty()，它可以配置光标以容易阅读的方式来显示结果，
> db.users.update({name: "linke"}, {$set: { database: { mongo: ["get", "update"]}}})
> db.users.update({"database.mongo": "get"}, {$addToSet: {"database.mongo": "delete"}}, false, true)
我们给列表添加元素，最好还是使用$push或者%addToSet，这2个命令都是往数组中添加数据，但是第二个是唯一的，阻止了重复的数据。
第三个参数false,控制是否允许upsert.这个命令告诉更新操作，当一个文档不存在的时候是否插入它，这取决于更新操作是操作符更新还是替换更新
第四个参数true，表示是否是多个更新。默认情况下，mongoDB更新只针对第一个匹配文档。如果想更新所有匹配的文档，就必须显示指定这个参数
3. 删除数据
db.users.remove({num: 3}) 删除符合查询条件的文档
db.users.remove({}) 清空集合users里所有的文档内存 注意remove方法一定要有查询内容
db.users.drop() 删除集合及其附带的索引数据
4.其他shell
help 来获得更多关于shell的帮助信息
mongo --help 在启动mongo shell时还有许多参数选项可用。可用使用这个来显示这个列表
5.使用索引创建和查询
因为MongoDB shell也是个javaScript解析器
> for(i =0;i<200000; i++){
... db.numbers.save({nums:i});
... }
> db.numbers.count() 返回集合文档数量
> db.numbers.find({nums:{"$gte": 199995}})  查找nums大于等于199995
> db.numbers.find({nums: {"$gt": 20, "$lt": 30}}) 查找nums大于20小于30的值
当所有数据库接收到查询后，它必须弄清楚如何执行查询；这就是称为查询计划。explain描述了查询路径并且允许开发者通过确定查询使用的索引来诊断慢的查询。
> db.numbers.find({nums: {"$gt": 199995}}).explain("executionStats") 请求不同的模式并输出更详细的信息。
> db.numbers.createIndex({nums: 1}) 创建索引，表示为numbers集合中的所有文档的nums建立升序索引
6. 基本管理
> db.numbers.stats() 集合分析
> db.stats() 数据库和集合分析
无论提供什么功能，所有数据库命令实现都有个共同点，就是它们在一个叫做$cmd的虚拟集合上实现查询
> db.runCommand({dbstats:1})  执行结果跟db.stats() 显示的一样 也等价于 db.$cmd.findOne({dbstats:1})
> db.runcommand({collstats: "numbers"}) 执行结果跟db.numbers.stats()结果一样

MongoDB C++ driver C++驱动
1. 安装C++驱动在linux上 http://mongocxx.org/mongocxx-v3/installation/linux/ 
 yum install libbson 安装的时候会出现没有任何匹配的问题: https://www.opsit.cn/4896.html 

cmake ..                                \
    -DCMAKE_BUILD_TYPE=Release          \
    -DCMAKE_INSTALL_PREFIX=/usr/local \
    -CMAKE_PREFIX_PATH  = "libbson-1.0"

 Add the installation prefix of "libbson-1.0" to CMAKE_PREFIX_PATH or set
  "libbson-1.0_DIR" to a directory containing one of the above files.  If
  "libbson-1.0" provides a separate development package or SDK, be sure it
  has been installed.

2. 驱动工作原理:
所有的MongoDB驱动都执行三个主要的功能:
首先，生成MOngoDB对象ID。默认都存储在所有的文档的_id字段里。
其次，驱动会把任意语言表示的文档对象转换为BSON或者从BSON转换回来，BSON是MOngoDB使用的二进制的JSON格式。
最后，使用TCP socket与数据库连接通信，此时使用的是MongoDB对象

3.MongoDB 文档对象ID
MongoDB对象ID被设计成全局唯一，这意味着它可以在特定的上下文里确保唯一。
MongoDB对象ID格式：最重要的4个字节包含这标准unix时间戳.后面三个字节是机器ID，紧跟着是2个字节的进程ID。最后三个字节存储的是进程本地计数器。
使用MongoDB对象一个附加的好处就是它带有时间戳。绝大部分驱动都允许我们获取时间戳，因此提供了文档的创建时间，可以解析出最近的秒数。

核心概念: 数据库，集合，文档
--数据库: 
1. 数据库时集合和索引的命名空间和物理分组。
在MongoDB Shell里，使用javaScript运行dropDatabase()方法:
use databaseName
db.dropDatabase(); 
删除数据库的时候要格外小心，因为没有办法回滚操作，它会从磁盘上删除数据库文件。
2. 数据库文件和分配
当创建数据库的时候，MongoDB会在磁盘上分配一系列数据库文件集合，包括所有的集合，索引还有其他元数据。
注意mongod.lock文件，它可以存储服务器进程ID.不要删除或者修改锁文件，除非你正在从宕机事故中恢复数据。
数据库中每个集合和索引的元数据有自己的命名空间文件，它的组织形式是哈希表。默认情况下。ns文件固定大小为16MB，它大约允许存储26000个数据，这意味着数据库中索引和集合的数目总和不能超过26000.实际上不会有这么多索引和集合，但是如果真的需要比这个还多，则我们启动mongod时通过-nssize修改
MongoDB需要以预分配空间的方式来确保足够多的数据可以持续存储在文件中。这种方式下，当用户查询和更新数据时候，这些操作会在临近的区域执行而不是夸磁盘进行。 随着持续添加数据到数据库，MongoDB会持续分配更多的数据文件，每个新数据文件会是前一个数据文件的两倍大小，直到最大的文件达到2GB的上限为止。
> db.stats()
{
        "db" : "test",
        "collections" : 2,
        "views" : 0,
        "objects" : 200001,
        "avgObjSize" : 36.000004999975,
        "dataSize" : 7200037,  // 数据库里实际BSON数据的大小，
        "storageSize" : 2699264, //包括额外的为集合增长预留的空间，还有未删除的空间
        "indexes" : 3,
        "indexSize" : 4313088,
        "totalSize" : 7012352,
        "scaleFactor" : 1,
        "fsUsedSize" : 4275105792,
        "fsTotalSize" : 18238930944,
        "ok" : 1
}

-- 集合:
集合是结构或概念上相似的文档的容器。集合名字可能包含数字，字母或者圆点符号。从内部来说，集合名字是通过其命名空间来区分的，它包含所属数据库名字。因此，users技术上指的是test.users,完全限定的集合名字不能超过128个字符
db.createCollection("users") -- MongoDB 提供了一个创建集合的命令
> db.t.renameCollection("tt") -- 重命名集合"t"为"tt"
固定集合：固定集合也指有数量上限的集合。固定集合最初为高性能日志场景设计的。它与标准集合不同，因为有固定文档数量。这意味着一旦达到集合上限，后续的插入将会覆盖最先插入的文档数据。
> db.createCollection("aimer", {capped: true, size: 2000}) 创建一个大小为2000字节的固定集合aimer
> db.createCollection("aimer1", {capped: true, size: 2000, max:10}) 创建一个大小为2000字节最大文档数量为10的固定集合aimer，但是大小配置size具备优先
固定集合不支持删除操作
TTL集合: MongoDB也允许在特定时间后废弃文档数据，有时候也叫做生存时间time-to-live集合
db.revires.createIndex({time_field: 1}, {expireAfterSeconds: 60}) 这个命令会在time_field字段上创建索引，这个字段会定期检查时间戳，与当前时间值比较。如果time_field与当前时间值的差距大于expireAfterSeconds设置，文档就会自动被删除。
TTL所有还有几个限制。我们不能在_id上字段建立TTL索引，或者在其他建立好的索引的字段建立TTL索引。

--文档:
所有的文档在发送给MongoDB之前都序列化为BSON格式,以后再从BSON反序列化。
注意, 不能序列化任意哈希数据结构.要做到无错序列化，key名字就必须有效，而且每个值必须可以转换为BSON类型。有效的key名字由最大255B长度的字符串组成。字符串可以由任意合法的ASCII字符组成，但是又三个例外：不能由$开始
注意！！！！！！！！文档key名也会存储在文档里面，所以才有这样的命名规则，合适的key名字可以节约空间
文档直接的一部分数据结构:
1. 字符串: 所有字符串必须使用UTF-8编码。
2. 数字: BSON指定了三种数据类型double, int , long.这意味着BSON可以编码任意IEEE浮点值以及任意8B长度的有符号整数。
-- 使用专门的$type操作符查询BSON类型，$type:1代表的是double, $type:18表示的是64位的整数类型‘’
> db.revires.insert({"num": 1})
WriteResult({ "nInserted" : 1 })
> db.revires.insert({"num": NumberLong(1)})
WriteResult({ "nInserted" : 1 })
> db.revires.find({"num":1})
{ "_id" : ObjectId("60344189e81a69fa6dd88188"), "num" : 1 }
{ "_id" : ObjectId("60344191e81a69fa6dd88189"), "num" : NumberLong(1) }
> db.revires.find({"num": {$type:1}})
{ "_id" : ObjectId("60344189e81a69fa6dd88188"), "num" : 1 }
> db.revires.find({"num": {$type:18}})
{ "_id" : ObjectId("60344191e81a69fa6dd88189"), "num" : NumberLong(1) }
文档的限制：！！！！！
1.BSON文档大小限制为16MB。限制它的原因有2个: 第一，阻止开发者创建无意义的数据模型， 第二，16MB的限制与性能相关，在服务器段，查询大的文档时需要在发送给客户端之前把文档拷贝在缓存里。这个拷贝工作非常昂贵，特定当客户端不需要整个文档时。此外，一旦发送数据，这就是跨网格网络传输数据的工作,而且客户端确定要反序列化它，成本恒高，尤其是创建GB打大文件数据时候
> db.isMaster()
{
        "ismaster" : true,
        "topologyVersion" : {
                "processId" : ObjectId("603436566e2c8a1521a511e0"),
                "counter" : NumberLong(0)
        },
        "maxBsonObjectSize" : 16777216,   // 文档限制大小
        "maxMessageSizeBytes" : 48000000,
        "maxWriteBatchSize" : 100000,
        "localTime" : ISODate("2021-02-22T23:49:01.842Z"),
        "logicalSessionTimeoutMinutes" : 30,
        "connectionId" : 1,
        "minWireVersion" : 0,
        "maxWireVersion" : 9,
        "readOnly" : false,
        "ok" : 1
}
2. MongoDb文档的嵌套深套最大限制为100.嵌套就是文档里包含新的文档。
大量插入：大量插入对于性能非常有帮助，这意味着只需要一个连接就可以插入大量的数据，而不需要大量独立地来回往返。这个方法有个限制，所以，如果要插入100W个文档，我们就必须吧它们分割为多个大量插入的文档组。用户经常询问到底多大的插入是理想的，数据库设置的插入操作上限是16MB。经验证明，最有效的大量插入在这个限制下都可以正常工作。

第五章:构建查询

> db.users.findOne({"name": "test"}) 查找一个name为"test"的文档
find返回的是一个游标对象，findOne返回的是文档,如果findOne在数据库查询多个项目的，他就会自然排序文档集合中返回第一个项目。大多数情况下这个顺序就是插入集合的顺序。
> db.users.find().skip(2)  跳开前两条查询
> db.users.find().skip(2).limit(2) 跳开前两条文档，并返回后面2个文档
>db.users.find().sort({"name": 1}) 以name正序查询
> db.users.find().sort({"name": -1}) 以name反序查询
> db.users.find({"ii": null}) key为"ii"不存在的文档查询返回

--------范围查询
运算符:     描述:
$lt	小于
$gt	大于
$lte	小于等于
$gte 	大于等于

范围查询一个常见的错误就是重覆搜索键: 出现这种情况之后最后一个查询生效
> db.users.find({"num": {"$gt": 3}, "num": {"$lte": 5}})
{ "_id" : ObjectId("603a6545910155464843cd17"), "num" : 3 }
{ "_id" : ObjectId("603a65f2910155464843cd18"), "num" : 3 }
{ "_id" : ObjectId("603a65f5910155464843cd19"), "num" : 5 }
> db.users.find({"num": {"$gt": 3, "$lte": 5}})
{ "_id" : ObjectId("603a65f5910155464843cd19"), "num" : 5 }

> db.users.find()
{ "_id" : 1 }
{ "_id" : 2 }
{ "_id" : 3 }
{ "_id" : ObjectId("603a6545910155464843cd17"), "num" : 3 }
{ "_id" : ObjectId("603a65f2910155464843cd18"), "num" : 3 }
{ "_id" : ObjectId("603a65f5910155464843cd19"), "num" : 5 }
{ "_id" : ObjectId("603a65f8910155464843cd1a"), "num" : 6 }
{ "_id" : ObjectId("603a6606910155464843cd1b"), "num" : "a" }
{ "_id" : ObjectId("603a6608910155464843cd1c"), "num" : "b" }
{ "_id" : ObjectId("603a660a910155464843cd1d"), "num" : "c" }
> db.users.find({"num": {'$gte': "a"}}) !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!范围查询匹配值仅仅当他们含有相同类型的值才进行比较
{ "_id" : ObjectId("603a6606910155464843cd1b"), "num" : "a" }
{ "_id" : ObjectId("603a6608910155464843cd1c"), "num" : "b" }
{ "_id" : ObjectId("603a660a910155464843cd1d"), "num" : "c" }
> db.users.find({"num": {'$gte': 1}})
{ "_id" : ObjectId("603a6545910155464843cd17"), "num" : 3 }
{ "_id" : ObjectId("603a65f2910155464843cd18"), "num" : 3 }
{ "_id" : ObjectId("603a65f5910155464843cd19"), "num" : 5 }
{ "_id" : ObjectId("603a65f8910155464843cd1a"), "num" : 6 }

设置运算符
操作符	描述
$in	如果任意参数在引用集合里，则匹配
$all	如果所有参数在引用集合里而且被使用咋包含数组的文档中，则匹配
$nin	如果没有参数在引用的集合里，则匹配

> db.users.find()
{ "_id" : 1 }
{ "_id" : 2 }
{ "_id" : 3 }
{ "_id" : ObjectId("603a6545910155464843cd17"), "num" : 3 }
{ "_id" : ObjectId("603a65f2910155464843cd18"), "num" : 3 }
{ "_id" : ObjectId("603a65f5910155464843cd19"), "num" : 5 }
{ "_id" : ObjectId("603a65f8910155464843cd1a"), "num" : 6 }
{ "_id" : ObjectId("603a6606910155464843cd1b"), "num" : "a" }
{ "_id" : ObjectId("603a6608910155464843cd1c"), "num" : "b" }
{ "_id" : ObjectId("603a660a910155464843cd1d"), "num" : "c" }
> db.users.find({"num": {"$in": [3, 5, "a"]}})
{ "_id" : ObjectId("603a6545910155464843cd17"), "num" : 3 }
{ "_id" : ObjectId("603a65f2910155464843cd18"), "num" : 3 }
{ "_id" : ObjectId("603a65f5910155464843cd19"), "num" : 5 }
{ "_id" : ObjectId("603a6606910155464843cd1b"), "num" : "a" }
> db.users.find({"num": {"$nin": [3, 5, "a"]}})
{ "_id" : 1 }
{ "_id" : 2 }
{ "_id" : 3 }
{ "_id" : ObjectId("603a65f8910155464843cd1a"), "num" : 6 }
{ "_id" : ObjectId("603a6608910155464843cd1c"), "num" : "b" }
{ "_id" : ObjectId("603a660a910155464843cd1d"), "num" : "c" }
> db.users.find({"num": {"$all": [3]}})
{ "_id" : ObjectId("603a6545910155464843cd17"), "num" : 3 }
{ "_id" : ObjectId("603a65f2910155464843cd18"), "num" : 3 }
> db.users.find({"num": {"$all": [5]}})
{ "_id" : ObjectId("603a65f5910155464843cd19"), "num" : 5 }
选择性是一种使用索引缩小查询结果的能力。由于$ne和$nin运算符不是选择的，因此，当我们使用集合运算符时，记住$in和$all可以利用索引，但$nin不能因此而集合浏览。如果我们使用$nin，就尝试使用它结合另一个使用索引的查询项。最后找到不同的方式来表示这种查询。

--布尔运算符
操作符	 	描述
$ne		不匹配参数条件
$not		不匹配结果
$or		有一个条件匹配就成立
$nor		所有条件都不匹配
$and		所有条件都匹配
$exists 		判断元素是否存在

> db.users.find()
{ "_id" : 1 }
{ "_id" : 2 }
{ "_id" : 3 }
{ "_id" : ObjectId("603a6545910155464843cd17"), "num" : 3 }
{ "_id" : ObjectId("603a65f2910155464843cd18"), "num" : 3 }
{ "_id" : ObjectId("603a65f5910155464843cd19"), "num" : 5 }
{ "_id" : ObjectId("603a65f8910155464843cd1a"), "num" : 6 }
{ "_id" : ObjectId("603a6606910155464843cd1b"), "num" : "a" }
{ "_id" : ObjectId("603a6608910155464843cd1c"), "num" : "b" }
{ "_id" : ObjectId("603a660a910155464843cd1d"), "num" : "c" }
> db.users.find({"num": {"$ne": 3}})
$ne，并不等同于元素安抚，作用并不如我们所预期。在操作中，最佳使用方式是结合一个其他的运算符。否则，会因为不是使用索引而造成效率低下。
{ "_id" : 1 }
{ "_id" : 2 }
{ "_id" : 3 }
{ "_id" : ObjectId("603a65f5910155464843cd19"), "num" : 5 }
{ "_id" : ObjectId("603a65f8910155464843cd1a"), "num" : 6 }
{ "_id" : ObjectId("603a6606910155464843cd1b"), "num" : "a" }
{ "_id" : ObjectId("603a6608910155464843cd1c"), "num" : "b" }
{ "_id" : ObjectId("603a660a910155464843cd1d"), "num" : "c" }
> db.users.find({"num": {"$not": {"$gte": 6}}})
$not 不匹配MongoDB的运算符或者正则表达式的查询结果。大多数查询操作已经支持否定匹配形式，上面的查询会返回所有小于6的文档，包括没有"num"字段的文档
{ "_id" : 1 }
{ "_id" : 2 }
{ "_id" : 3 }
{ "_id" : ObjectId("603a6545910155464843cd17"), "num" : 3 }
{ "_id" : ObjectId("603a65f2910155464843cd18"), "num" : 3 }
{ "_id" : ObjectId("603a65f5910155464843cd19"), "num" : 5 }
{ "_id" : ObjectId("603a6606910155464843cd1b"), "num" : "a" }
{ "_id" : ObjectId("603a6608910155464843cd1c"), "num" : "b" }
{ "_id" : ObjectId("603a660a910155464843cd1d"), "num" : "c" }
> db.users.find({"num": {"$not": {"$lte": 6}}})
{ "_id" : 1 }
{ "_id" : 2 }
{ "_id" : 3 }
{ "_id" : ObjectId("603a6606910155464843cd1b"), "num" : "a" }
{ "_id" : ObjectId("603a6608910155464843cd1c"), "num" : "b" }
{ "_id" : ObjectId("603a660a910155464843cd1d"), "num" : "c" }
> db.users.find({"$or" :[{"num": 3}, {"num": 5}]})
有个重点：如果可能值的范围是相同的关键字, 就是用$in替代。
{ "_id" : ObjectId("603a6545910155464843cd17"), "num" : 3 }
{ "_id" : ObjectId("603a65f2910155464843cd18"), "num" : 3 }
{ "_id" : ObjectId("603a65f5910155464843cd19"), "num" : 5 }
> db.users.find({"$nor" :[{"num": 3}, {"num": 5}]})
{ "_id" : 1 }
{ "_id" : 2 }
{ "_id" : 3 }
{ "_id" : ObjectId("603a65f8910155464843cd1a"), "num" : 6 }
{ "_id" : ObjectId("603a6606910155464843cd1b"), "num" : "a" }
{ "_id" : ObjectId("603a6608910155464843cd1c"), "num" : "b" }
{ "_id" : ObjectId("603a660a910155464843cd1d"), "num" : "c" }
> db.users.find({"$and" :[{"num": 6}, {"_id": ObjectId("603a65f8910155464843cd1a")}]})
我们仅当不能使用更简单的方式表示AND关系时菜使用$and运算符。
{ "_id" : ObjectId("603a65f8910155464843cd1a"), "num" : 6 }
> db.users.find({"num": {"$exists": false}})
{ "_id" : 1 }
{ "_id" : 2 }
{ "_id" : 3 }
> db.users.find({"num": {"$exists": true}})
{ "_id" : ObjectId("603a6545910155464843cd17"), "num" : 3 }
{ "_id" : ObjectId("603a65f2910155464843cd18"), "num" : 3 }
{ "_id" : ObjectId("603a65f5910155464843cd19"), "num" : 5 }
{ "_id" : ObjectId("603a65f8910155464843cd1a"), "num" : 6 }
{ "_id" : ObjectId("603a6606910155464843cd1b"), "num" : "a" }
{ "_id" : ObjectId("603a6608910155464843cd1c"), "num" : "b" }
{ "_id" : ObjectId("603a660a910155464843cd1d"), "num" : "c" }

匹配子文档查询
> db.users.find()
{ "_id" : ObjectId("603a723c910155464843cd1e"), "param" : { "age" : 1, "cur" : { "RMB" : 1, "KOR" : 2 } } }
{ "_id" : ObjectId("603a7249910155464843cd1f"), "param" : { "age" : 1, "cur" : { "RMB" : 12, "KOR" : 23 } } }
{ "_id" : ObjectId("603a724b910155464843cd20"), "param" : { "age" : 1, "cur" : { "RMB" : 12, "KOR" : 233 } } }
{ "_id" : ObjectId("603a724d910155464843cd21"), "param" : { "age" : 1, "cur" : { "RMB" : 12, "KOR" : 2343 } } }
> db.users.find({"param.cur.RMB":1})
我们使用(.)分离有关关键字查询此类对象
{ "_id" : ObjectId("603a723c910155464843cd1e"), "param" : { "age" : 1, "cur" : { "RMB" : 1, "KOR" : 2 } } }
> db.users.find({"param.cur": {"RMB": 1, "KOR":2}})
除了匹配单一子文档属性，还可以匹配这个呢个项目。重点是意识到像这样的查询去匹配一个实体对象，将执行严格的逐字节比较工作，这意味下面跟上面的 哪怕字段名(“RMB”“KOR”)跟数值（“1”“2”）但是下面的还是查找不到数据
{ "_id" : ObjectId("603a723c910155464843cd1e"), "param" : { "age" : 1, "cur" : { "RMB" : 1, "KOR" : 2 } } }
> db.users.find({"param.cur": {"KOR": 2, "RMB":1}})

数组:
数组给文档模型更多的支持。数组提供了丰富又易于理解的文档。按理说，MongoDB易于查询和索引数组类型，而事实上，最简单的数组查询看起来就像查询任何其他文档类型
数组操作符
$elemMatch  如果提供的所有词语在相同的子文档中，则匹配
$size 	 如果子文档数组大小与提供文本值相同，则匹配


> db.users.find()
{ "_id" : ObjectId("603a78b3910155464843cd22"), "hobby" : [ { "basketball" : true, "football" : false }, { "tenis" : true }, { "ballet" : true } ] }
{ "_id" : ObjectId("603a78dd910155464843cd23"), "hobby" : [ { "basketball" : true, "football" : false, "num" : 1 }, { "tenis" : true, "num" : 1 } ] }
> db.users.find({"hobby.1.num": 1}) 
当我们需要对查询有更多的控制时，我们可以在特定位置的数组使用点符号查询。上面是查询hobby第二个num是1 的文档集合
注意，无论字段指向子文档还是子文档的数组，我们都使用相同的点符号，点符号很强大，并且其一致性令人放心。
{ "_id" : ObjectId("603a78dd910155464843cd23"), "hobby" : [ { "basketball" : true, "football" : false, "num" : 1 }, { "tenis" : true, "num" : 1 } ] }杀
> db.users.find({"hobby": {"$elemMatch": {"basketball": true, "num": 1}}})
{ "_id" : ObjectId("603a78dd910155464843cd23"), "hobby" : [ { "basketball" : true, "football" : false, "num" : 1 }, { "tenis" : true, "num" : 1 } ] }
> db.users.find({"hobby": {"$size": 2}})
$size运算符不能使用索引和限制来进行准确匹配（我们的不能指定sizes的范围),因此，如果我们需要基于数组的大小执行查询，我么可以在文档自身的属性里缓存并手动更新它。
{ "_id" : ObjectId("603a78dd910155464843cd23"), "hobby" : [ { "basketball" : true, "football" : false, "num" : 1 }, { "tenis" : true, "num" : 1 } ] }4

javaScript 查询元素符

$where 执行任意javaScript来选择文档
> db.users.find({"$where": "this.hobby.num = 1"})
{ "_id" : ObjectId("603a78b3910155464843cd22"), "hobby" : [ { "basketball" : true, "football" : false }, { "tenis" : true }, { "ballet" : true } ] }
{ "_id" : ObjectId("603a78dd910155464843cd23"), "hobby" : [ { "basketball" : true, "football" : false, "num" : 1 }, { "tenis" : true, "num" : 1 } ] }

我们可能不想使用这种查询工作，javaScript不能使用索引，并且带来大量费用，因为他们必须在javaScript解析器的上下文中评估并且是单线程。
使用javaScrpt表达式时候，至少结合一个其他查询运算符。使用其他查询运算符会消减结果集，减少必须加载到javaScript上下文文档的数目。
除了意识到随之而来的性能消耗，还必须注意javaScript注意攻击的可能性。每当允许用户直接输入代码到javaScript查询，就可能产生注入攻击。

正则表达式
$regex 匹配元素对应提供个regex（正则表达式）项
正则表达式查询不能使用索引并且执行的时间比大多数选择器更长，我们建议节制性地使用他们
db.reviews.find({"text": /best|worst/i"}) 
我们使用i正则表达式标签以指示区分大小写。 使用不区分大小分标志会带来不利后果：它拒绝使用任何索引。在MongoDB中总是区分大小写。

其他查询运算符
$mod[(quotient), (result)]  如果元素除以除数符合结果则匹配
$type 如果元素的类型符合指定的BSON类型则匹配
$text 允许在建立文本索引的字段上执行文本搜索

> db.users.find()
{ "_id" : ObjectId("603a80ae910155464843cd24"), "num" : 3 }
{ "_id" : ObjectId("603a80b0910155464843cd25"), "num" : 5 }
> db.users.find({"num": {"$mod": [3, 0]}})   // 查询num 除以3余0的文档
{ "_id" : ObjectId("603a80ae910155464843cd24"), "num" : 3 }

查询选择:
$slice: 选择返回文档的子集


> db.users.find()
{ "_id" : ObjectId("603a82c8910155464843cd26"), "num" : 1, "hobby" : [ "basketball", "football" ], "address" : { "title" : { "shegn" : "GD", "qu" : "nanhai" } } }
{ "_id" : ObjectId("603a82d8910155464843cd27"), "num" : 2, "hobby" : [ "basketball", "tenis" ], "address" : { "title" : { "shegn" : "SH", "qu" : "nanhai" } } }
{ "_id" : ObjectId("603a82e6910155464843cd28"), "num" : 3, "hobby" : [ "basketball3", "t3enis" ], "address" : { "title" : { "shegn" : "S3H", "qu" : "nanhai" } } }
{ "_id" : ObjectId("603a82f3910155464843cd29"), "num" : 4, "hobby" : [ "basketball3", "t3enis" ], "address" : { "title" : { "shegn" : "S4H", "qu" : "hai" } } }
> db.users.find({}, {"hobby": 1})
{ "_id" : ObjectId("603a82c8910155464843cd26"), "hobby" : [ "basketball", "football" ] }
{ "_id" : ObjectId("603a82d8910155464843cd27"), "hobby" : [ "basketball", "tenis" ] }
{ "_id" : ObjectId("603a82e6910155464843cd28"), "hobby" : [ "basketball3", "t3enis" ] }
{ "_id" : ObjectId("603a82f3910155464843cd29"), "hobby" : [ "basketball3", "t3enis" ] }
> db.users.find({}, {"hobby": 0})
{ "_id" : ObjectId("603a82c8910155464843cd26"), "num" : 1, "address" : { "title" : { "shegn" : "GD", "qu" : "nanhai" } } }
{ "_id" : ObjectId("603a82d8910155464843cd27"), "num" : 2, "address" : { "title" : { "shegn" : "SH", "qu" : "nanhai" } } }
{ "_id" : ObjectId("603a82e6910155464843cd28"), "num" : 3, "address" : { "title" : { "shegn" : "S3H", "qu" : "nanhai" } } }
{ "_id" : ObjectId("603a82f3910155464843cd29"), "num" : 4, "address" : { "title" : { "shegn" : "S4H", "qu" : "hai" } } }
> db.users.find({}, {"hobby": {"$slice": [1,1]}}) 
$slice:可以取两个元素数组，其中的值分别表示返回跳过和限制的页数。
{ "_id" : ObjectId("603a82c8910155464843cd26"), "num" : 1, "hobby" : [ "football" ], "address" : { "title" : { "shegn" : "GD", "qu" : "nanhai" } } }
{ "_id" : ObjectId("603a82d8910155464843cd27"), "num" : 2, "hobby" : [ "tenis" ], "address" : { "title" : { "shegn" : "SH", "qu" : "nanhai" } } }
{ "_id" : ObjectId("603a82e6910155464843cd28"), "num" : 3, "hobby" : [ "t3enis" ], "address" : { "title" : { "shegn" : "S3H", "qu" : "nanhai" } } }
{ "_id" : ObjectId("603a82f3910155464843cd29"), "num" : 4, "hobby" : [ "t3enis" ], "address" : { "title" : { "shegn" : "S4H", "qu" : "hai" } } }
> db.users.find({}, {"address.title.shegn": 1})
{ "_id" : ObjectId("603a82c8910155464843cd26"), "address" : { "title" : { "shegn" : "GD" } } }
{ "_id" : ObjectId("603a82d8910155464843cd27"), "address" : { "title" : { "shegn" : "SH" } } }
{ "_id" : ObjectId("603a82e6910155464843cd28"), "address" : { "title" : { "shegn" : "S3H" } } }
{ "_id" : ObjectId("603a82f3910155464843cd29"), "address" : { "title" : { "shegn" : "S4H" } } }

skip和limit已经没有什么神秘的了，这些查询选项总是如期望运行。但我们应该小心使用skip（值大于10000），因为这种查询服务要求扫描的文档等于skip值。假如我们在对百万个文档按日期降序进行分页排序，每页有10个结果，这意味着查询显示第50000页面包含50万个skip，这种效率很低。更好的策略是完全忽略skip并且将范围添加到查询


--- 《第六章》 聚合
聚合框架是MongoDB的高级查询语言，它允许我们通过的转换和合并由多个文档中的数据来生成新的在单个文档里不存在的文档信息。

为调用聚合框架就要定义一个管道.聚合管道里的每一步输出都作为下一步的输入。每一步都在输入文档执行单个操作并生成输出文档。
聚合管道操作包含下面几个部分：
$project: --- 指定输出文档里的字段（项目化）
$match -- 选择要处理的文档，与find()类似
$limit -- 限制传递给下一步的文档数量
$skip -- 跳过一定数量的文档
$unwind -- 扩展数组，为每个数组入口生成一个输出文档。
$group -- 根据key来分组文档。
$sort -- 排序文档
$geoNear -- 选择某个地理位置附件的文档
$out -- 把管道的结果写入某个集合
$redact -- 控制特定数据的访问

注意，聚合管道里的结果是个光标，指向允许处理任意数量结果，每次一个文档的指针。要查询单个文档，可以使用next()函数返回光标中的第一个文档。
注意输入文档的字段通常通过前缀美元符($)指定
> db.users.aggregate([ {$match: {"num": 1}}, {$group: {_id: "$num", count : {$sum : 1}}} ])
{ "_id" : 1, "count" : 4 }
> db.users.aggregate([{$match: {"num": 1}},{$group: { _id: "$num", averge: {$avg: "$id"}}}]) -- average 输出平均分
> db.users.aggregate([{$match: {"num": {"$in": [1, 2, 3]}}},{$group: { _id: "$num", averge: {$avg: "$id"}}}]).toArray() -- toArray()为每"$num"统计
注意!!!: 非常重要的是$match要在$group面前，我们不能搞反了顺序，把$match放到$group后面。返回的结果是一样的。但是这样做会让MongoDB计算所有商品的评价数量，然后抛弃所有的，只保留一个结果。通过$match前置，就可以大大减少$group操作符要处理的文档数量。

-- 连接集合
虽然从MongoDB 2.6 开始MongoDB不允许自动连接，但是有多种方式提供等价的SQL连接
一种选择是使用forEach函数来处理聚合命令返回的光标，并且使用伪连接添加名字。
> db.users.aggregate([{$group: {_id: "$num"}}]).forEach(function( doc){ 
	doc.value = 1; 
	db.usersForEach.insertOne(doc);
})
db.users.
> show collections
users
usersForEach
> db.usersForEach.find()
{ "_id" : 1, "value" : 1 }
{ "_id" : 2, "value" : 1 }
{ "_id" : 3, "value" : 1 }
注意：！！！伪连接很慢

使用$out操作符，可以自动把聚合管道结果的保存到即集合里。如果集合不存在，则$out操作符将会吃醋昂见一个集合，或者如果存在就会完全去掉现有的集合。此外，如果创建新的集合失败的话，MOngoDB不会修改的之前的集合。
> db.users.aggregate([
... {$group: {_id: "$num", _sum: {$sum: 1}}},
... {$out: "outPutUsers"}
... ])
> db.outPutUsers.find()
{ "_id" : 1, "_sum" : 4 }
{ "_id" : 2, "_sum" : 2 }
{ "_id" : 3, "_sum" : 1 }
> db.users.aggregate([ {$group: {_id: "$num", _num: {$sum: 1}}}, {$out: "outPutUsers"} ])
> db.outPutUsers.find()
{ "_id" : 2, "_num" : 2 }
{ "_id" : 3, "_num" : 1 }
{ "_id" : 1, "_num" : 4 }

$project 操作符允许我们过滤可以传递给管道下一个阶段的字段。虽然$mathc允许我们通过限制文档数量传递下一步的数据量，但是$project可以用来限制每个传给下一步文档的大小。限制每个文档的大小可以改善性能，尤其是在处理打文档并且只需要每个文档一部分数据的时候。

> db.users.aggregate([ {$project: {num:1}} ])
{ "_id" : ObjectId("603ec6742425f8a1f9f5542b"), "num" : 1 }
{ "_id" : ObjectId("603ec6772425f8a1f9f5542c"), "num" : 1 }
{ "_id" : ObjectId("603ec6792425f8a1f9f5542d"), "num" : 1 }
{ "_id" : ObjectId("603ec67c2425f8a1f9f5542e"), "num" : 1 }
{ "_id" : ObjectId("603ec6822425f8a1f9f5542f"), "num" : 2 }
{ "_id" : ObjectId("603ec6852425f8a1f9f55430"), "num" : 2 }
{ "_id" : ObjectId("603ec68a2425f8a1f9f55431"), "num" : 3 }

$unwind，这个操作符允许我们扩展数组，为每个输入文档的数组生成一个输出文档。因此，它可以额提供另外一种类型MongoDB连接，这样我们就可以使用每个子文档去连接文档。 
> db.users.find()
{ "_id" : ObjectId("60410011932c18c2765ba38d"), "id" : 1, "skill" : [ "basketball" ] }
{ "_id" : ObjectId("60410018932c18c2765ba38e"), "id" : 2, "skill" : [ "ball" ] }
{ "_id" : ObjectId("6041001e932c18c2765ba38f"), "id" : 3, "skill" : [ "football" ] }
{ "_id" : ObjectId("6041013e932c18c2765ba390"), "id" : 1, "skill" : [ "basketball", "tenis" ] }
> db.users.aggregate([ {$project: {skill: 1}}, {$unwind: '$skill'}, {$group: {_id: '$skill'}} ])
{ "_id" : "tenis" }
{ "_id" : "football" }
{ "_id" : "basketball" }
{ "_id" : "ball" }
聚合管道里的第一个操作符$projcect, 限制传递给下一阶段的字段属性，它对于使用$unwind操作符非常重要。使用$unwind将会为数组里的每个元素生成一个输出文档，当想要的限制这些输出结果的大小时，$project操作符的作用就体现出来了

重塑文档:
MongoDB的聚合管道包含许多可以用来重塑文档的函数，因此可以生成一个包含最初文档没有的字段的新文档。我们通常会与$project操作符一起使用这些函数。
最简单的重塑功能就是把一个字段重命名:
> db.users.find()
{ "_id" : 1, "subject" : [ "computer" ], "name" : "cheer", "date" : ISODate("2021-03-14T10:35:48.844Z") }
{ "_id" : 2, "subject" : [ "science" ], "name" : "cheer1", "date" : ISODate("2021-03-14T10:36:11.991Z") }
{ "_id" : 4, "subject" : [ "history" ], "name" : "cheer2", "date" : ISODate("2021-03-14T10:37:37.864Z") }
{ "_id" : 5, "subject" : [ "social" ], "name" : "cheer3", "date" : ISODate("2021-03-14T10:37:40.757Z") }
{ "_id" : 6, "subject" : [ "math" ], "name" : "cheer4", "date" : ISODate("2021-03-14T10:37:43.144Z") }
{ "_id" : 7, "subject" : [ "Chinese" ], "name" : "cheer5", "date" : ISODate("2021-03-14T10:37:45.280Z") }
{ "_id" : 8, "subject" : [ "English" ], "name" : "cheer6", "date" : ISODate("2021-03-14T10:37:47.721Z") }
> db.users.aggregate([
... {$project: {newName: "$_id"}}
... ])
{ "_id" : 1, "newName" : 1 }
{ "_id" : 2, "newName" : 2 }
{ "_id" : 4, "newName" : 4 }
{ "_id" : 5, "newName" : 5 }
{ "_id" : 6, "newName" : 6 }
{ "_id" : 7, "newName" : 7 }
{ "_id" : 8, "newName" : 8 }

--字符串函数, 允许我们操作字符串
$concat:  连接2个或者更多字符串为一个字符串
$strcasecmp : 大小写敏感比较，返回数字
$substr: 获取字符串的自传
$toLower: 转换为小写字符串
$toUpper: 转换为大写字符串
> db.users.aggregate([
... {$project: {substrName: {$substr: ["$name", 2, 6]}, upperName: {$toUpper: "$name"}}}
... ])
{ "_id" : 1, "substrName" : "eer", "upperName" : "CHEER" }
{ "_id" : 2, "substrName" : "eer1", "upperName" : "CHEER1" }
{ "_id" : 4, "substrName" : "eer2", "upperName" : "CHEER2" }
{ "_id" : 5, "substrName" : "eer3", "upperName" : "CHEER3" }
{ "_id" : 6, "substrName" : "eer4", "upperName" : "CHEER4" }
{ "_id" : 7, "substrName" : "eer5", "upperName" : "CHEER5" }
{ "_id" : 8, "substrName" : "eer6", "upperName" : "CHEER6" }

-- 算数运算函数
$add 求和
$divide 除法
$mod 求余数
$multiply 升级
$subtract 减法

> db.users.aggregate([ {$project: {add:{$add: ["$_id", 1]}, divide: {$divide: ["$_id", 1]}, subtract: {$subtract: ["$_id", 1]}}} ])
{ "_id" : 1, "add" : 2, "divide" : 1, "subtract" : 0 }
{ "_id" : 2, "add" : 3, "divide" : 2, "subtract" : 1 }
{ "_id" : 4, "add" : 5, "divide" : 4, "subtract" : 3 }
{ "_id" : 5, "add" : 6, "divide" : 5, "subtract" : 4 }
{ "_id" : 6, "add" : 7, "divide" : 6, "subtract" : 5 }
{ "_id" : 7, "add" : 8, "divide" : 7, "subtract" : 6 }
{ "_id" : 8, "add" : 9, "divide" : 8, "subtract" : 7 }

--日期函数
$dayofYear: 一年365天中的某一天
$dayofMonth 一月中的某天
$dayofWeek 一周中的某一天，1表示周日
$year 日期的年份
$month 日期的月份 1~12
$week 一年中的某一周,0~53
$hour 日期中的小时,0~23
$minute 日期中的分钟 0~59
$second 日期中的秒 0~59
$millisecond 日期中的毫秒  0~999

> db.users.aggregate([ {$project: {day: {"$dayOfYear": "$date"}, month: {"$month": "$date"}, week: {"$dayOfWeek": "$date"}, hour: {"$hour":"$date"}}} ])
{ "_id" : 1, "day" : 73, "month" : 3, "week" : 1, "hour" : 10 }
{ "_id" : 2, "day" : 73, "month" : 3, "week" : 1, "hour" : 10 }
{ "_id" : 4, "day" : 73, "month" : 3, "week" : 1, "hour" : 10 }
{ "_id" : 5, "day" : 73, "month" : 3, "week" : 1, "hour" : 10 }
{ "_id" : 6, "day" : 73, "month" : 3, "week" : 1, "hour" : 10 }
{ "_id" : 7, "day" : 73, "month" : 3, "week" : 1, "hour" : 10 }
{ "_id" : 8, "day" : 73, "month" : 3, "week" : 1, "hour" : 10 }

--逻辑函数
$and true 与操作如果数组内所有的值都为true，则返回true
$cmp 如果两个数相等就返回0
$cond if ... then ... else 条件逻辑
$eq 两个值是否相等
$gt 值1是否大于值2
$get 值1是否大于等于值2
$ifNull 把null值/表达式转换为特定的值
$lt 值1是否小于值2
$lte 值1是否小于等于值2
$ne 值1是否不等于值2
$not 取反操作
$or 或，如果数组有一个true，就返回true
> db.users.aggregate([ {$project: {eq: {"$eq": ["$_id", 1]}}} ])
{ "_id" : 1, "eq" : true }
{ "_id" : 2, "eq" : false }
{ "_id" : 4, "eq" : false }
{ "_id" : 5, "eq" : false }
{ "_id" : 6, "eq" : false }
{ "_id" : 7, "eq" : false }
{ "_id" : 8, "eq" : false }

-- 集合操作符
$setEquals  如果两个集合的元素完全相同，则为true
$setIntersection 返回两个集合的公共元素
$setDifference 返回第一个集合中与第二个集合不同的元素
$setUnion 合并集合
$setIsSubset 如果第二个集合为第一个集合的子集，则为true
$anyElementTrue: 如果某个集合元素为true，则为true
$allElementsTrue true 如果所有集合都为true，则为true
> db.users.aggregate([ {"$project": {union: {"$setUnion": ["$subject", ["test11"]]}}} ])
{ "_id" : 1, "union" : [ "computer", "test11" ] }
{ "_id" : 2, "union" : [ "science", "test11" ] }
{ "_id" : 4, "union" : [ "history", "test11" ] }
{ "_id" : 5, "union" : [ "social", "test11" ] }
{ "_id" : 6, "union" : [ "math", "test11" ] }
{ "_id" : 7, "union" : [ "Chinese", "test11" ] }
{ "_id" : 8, "union" : [ "English", "test11" ] }

-- 其他函数
$meta 文本搜索
$size 返回数组大小
$map 对数组的每个成员应用表达式
$let 定义表达式内使用的变量
$literal 返回表达式的值,而不评估它。	

6.5 理解聚合管道性能
以下是主要影响聚合管道性能的关键点：
1. 尽早在管道里尝试减少文档的数量和大小
2. 索引只能用于$match和$sort操作，而且可以大大加速查询
3.在管道使用$match 和$sort之外的操作符后不能使用索引
4.如果使用分片(分片存储大数据集合)，则$match和$project会在单独的片上执行。一旦使用了其他操作符，其余的管道将会在主要片上执行。
有时候，特别是当使用聚合框架的时候要处理大量的数据，此时索引不是恰当的方式。但我们必须统计数据，通常我们可以提前生成数据并且使用$out存储到集合里。

--聚合管道选项
我们可以为aggregate()传递第二个参数来指定聚合调用,选项参数如下
1. explain() 运行管道并且只返回管道处理详细信息
> db.users.aggregate([ {$group: {_id: "$_id", sum : {$sum: true}}} ], {explain: true})
2. allowDiskUse -- 使用磁盘存储数据
如果我们处理超大型数据，管道返回了超过MongoDB RAM内存限制的100MB数据。修复数据很简单，就是使用allDiskUse:true参数就可以了
通常来说，使用allDiskUse参数可能降低管道的性能，所以只推荐在需要的时候使用。正如之前所说的，我们应该尝试限制管道处理文档的数量和带下，使用$match选择处理的文档，使用$project选择要处理的字段。
3. cursor-- 指定初始批处理的大小
聚合管道返回的光标支持如下调用:
cursor.hasNext() -- 确定结果集是否包含下一个元素
cursor.next() -- 返回结果集的下一个文档
cursor.toArray() --遍历结果集的每一行
cursor.forEach() --遍历结果集的每一行
cursor.map() -- 年里结果集的每一行，返回一个结果数组
cursort.itcount() -- 返回结果数量 -
cursor.pretty() -- 显示格式化结果

> db.users.aggregate([ {$group: {_id: "$name"}} ], {cursor:{batchSize: 3}})
{ "_id" : "cheer5" }
{ "_id" : "cheer2" }
{ "_id" : "cheer3" }
{ "_id" : "cheer1" }
{ "_id" : "cheer6" }
{ "_id" : "cheer" }
{ "_id" : "cheer4" }
> db.users.aggregate([ {$group: {_id: "$name"}} ], {cursor:{batchSize: 3}}).hasNext()
true
> db.users.aggregate([ {$group: {_id: "$name"}} ], {cursor:{batchSize: 3}}).next()
{ "_id" : "cheer5" }
> db.users.aggregate([ {$group: {_id: "$name"}} ], {cursor:{batchSize: 3}}).toArray()
[
        {
                "_id" : "cheer1"
        },
        {
                "_id" : "cheer6"
        },
        {
                "_id" : "cheer5"
        },
        {
                "_id" : "cheer2"
        },
        {
                "_id" : "cheer3"
        },
        {
                "_id" : "cheer4"
        },
        {
                "_id" : "cheer"
        }
]



第7章: 更新，原子操作和删除
文档更新概要
-- 通过替换更改
> db.users.find({_id: 1})
{ "_id" : 1, "subject" : [ "computer" ], "name" : "cheer", "date" : ISODate("2021-03-14T10:35:48.844Z") }
> db.users.update({_id: 1}, {"update": true})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.users.find({_id: 1})
{ "_id" : 1, "update" : true }

-- 通过操作符修改, 使用$set是几个特殊更新操作符之一，用于修改单个文档的name。这种情况下，更新请求更具目标性：找到文档，然后修改
> db.users.find({_id: 2})
{ "_id" : 2, "subject" : [ "science" ], "name" : "cheer1", "date" : ISODate("2021-03-14T10:36:11.991Z") }
> db.users.update({_id: 2}, {$set: {"name": "newName"}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.users.find({_id: 2})
{ "_id" : 2, "subject" : [ "science" ], "name" : "newName", "date" : ISODate("2021-03-14T10:36:11.991Z") }
> 

替换更新跟目标更新的优缺点:
替换是更通用的做法。但是目标更新通常可以获得更好的性能，因为，不需要往返服务器来获取并修改文档数据。而且，更要重要的是文档更新通常很少。因此，频繁使用目标更新意味着可以在序列化和传输数据上花费更少的时间。
此外，目标更新允许原子更新文档。例如，如果通过替换更新增加计数器，就可能会出现问题。如果读写之间发生变化修改呢？唯一的方式是使用乐观锁来实现原子更新。使用目标更新，可以使用$inc来原子性修改计数器。这意味着，即使大并发更新，每个$inc都会隔离操作，要么成功要么失败。

乐观锁定模式: 乐观锁定模式是一种确保干净更新数据但是不需要锁定数据的技术。但用户尝试保存修改的时候，可以包含一个尝试更新的时间戳，如果时间戳比更新保存的版本时间旧，就不允许更新。否则，就允许更新。
使用悲观锁定模式，记录会在事务里第一次访问时被锁定，直到事务结束，在此期间无法进行其他事务访问。

multi: 多个文档更新操作，如果没有multi只会更新第一个匹配的, 注意的是在文档级更新是原子性的，这意味着一条更新10个文档的语句的可能在更新3个文档后由于某些的原因失败。应用程序必须根据自己的策略来处理这些失败。
> db.foundation.find()
{ "_id" : 1, "entityType" : 1, "gaissonHero" : [ { "uid" : 1, "name" : "张飞", "hp" : 3 }, { "uid" : 1, "name" : "刘备", "hp" : 12 } ], "food" : 2 }
{ "_id" : 2, "entityType" : 1, "gaissonHero" : [ { "uid" : 1, "name" : "张飞1", "hp" : 3 }, { "uid" : 1, "name" : "刘备1", "hp" : 12 } ] }
{ "_id" : 3, "entityType" : 1, "gaissonHero" : [ { "uid" : 1, "name" : "关羽", "hp" : 3 }, { "uid" : 1, "name" : "关心", "hp" : 12 } ] }
{ "_id" : 4, "entityType" : 2, "gaissonHero" : [ { "uid" : 1, "name" : "马超", "hp" : 3 }, { "uid" : 1, "name" : "马虎", "hp" : 12 } ], "food" : 1 }
{ "_id" : 5, "entityType" : 2, "gaissonHero" : [ { "uid" : 1, "name" : "黄忠", "hp" : 3 }, { "uid" : 1, "name" : "黄色", "hp" : 12 } ], "food" : 1 }
> db.foundation.update({"entityType": 2}, {$set: {"food": 3}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.foundation.update({"entityType": 2}, {$set: {"food": 4}}, {multi: true})
WriteResult({ "nMatched" : 2, "nUpserted" : 0, "nModified" : 2 })
> db.foundation.find()
{ "_id" : 1, "entityType" : 1, "gaissonHero" : [ { "uid" : 1, "name" : "张飞", "hp" : 3 }, { "uid" : 1, "name" : "刘备", "hp" : 12 } ], "food" : 2 }
{ "_id" : 2, "entityType" : 1, "gaissonHero" : [ { "uid" : 1, "name" : "张飞1", "hp" : 3 }, { "uid" : 1, "name" : "刘备1", "hp" : 12 } ] }
{ "_id" : 3, "entityType" : 1, "gaissonHero" : [ { "uid" : 1, "name" : "关羽", "hp" : 3 }, { "uid" : 1, "name" : "关心", "hp" : 12 } ] }
{ "_id" : 4, "entityType" : 2, "gaissonHero" : [ { "uid" : 1, "name" : "马超", "hp" : 3 }, { "uid" : 1, "name" : "马虎", "hp" : 12 } ], "food" : 4 }
{ "_id" : 5, "entityType" : 2, "gaissonHero" : [ { "uid" : 1, "name" : "黄忠", "hp" : 3 }, { "uid" : 1, "name" : "黄色", "hp" : 12 } ], "food" : 4 }

输入位置定位符.这个符号($在gaissonHero.$)中使用自己来替代匹配选择器数组元素的索引，启用更新
> db.foundation.update({"gaissonHero.uid": 1}, {$set: {"gaissonHero.$.uid": 2}})

--- 原子文档处理
findAndModify命令
这个命令允许我们在同一个往返过程原子更新文档并返回它。原子更新就是一个不会被其他更新中断或者其他操作交互的操作。如果用户在我们找到这个文档后修改之前尝试修改此文档尼？这个查找不会成功。原子更新会阻止这个情况，所有其他操作必须等待原子更新完成才行。

这个命令需要拆分"query"和"update"
> db.foundation.find()
{ "_id" : 1, "diamod" : 1 }
{ "_id" : 2, "diamod" : 1 }
{ "_id" : 3, "entityType" : 1, "gaissonHero" : [ { "uid" : 1, "name" : "关羽", "hp" : 3 }, { "uid" : 1, "name" : "关心", "hp" : 12 } ] }
{ "_id" : 4, "entityType" : 2, "gaissonHero" : [ { "uid" : 1, "name" : "马超", "hp" : 3 }, { "uid" : 1, "name" : "马虎", "hp" : 12 } ], "food" : 4 }
{ "_id" : 5, "entityType" : 2, "gaissonHero" : [ { "uid" : 1, "name" : "黄忠", "hp" : 3 }, { "uid" : 1, "name" : "黄色", "hp" : 12 } ], "food" : 4 }
> db.foundation.findAndModify({
... query:{diamod: 1},
... update:{$set: {fakeDiamod: 3}}
... })
{ "_id" : 1, "diamod" : 1 }                --默认情况下.findAndModify会返回文档更新之后的装填
> db.foundation.findAndModify({ query:{diamod: 1}, update:{$set: {fakeDiamod: 322}} , "new":true})   --设置"new":true之后会返回修改之后的文档
{ "_id" : 1, "diamod" : 1, "fakeDiamod" : 322 }
> db.foundation.findAndModify({ query:{diamod: 1}, update:{$set: {fakeDiamod: 322}} })
{ "_id" : 1, "diamod" : 1, "fakeDiamod" : 322 }

-- upserts
有个问题非常常见，就是当文档存在时更新，文档不存在时插入数据。我们可以使用upsert来处理这种常见的问题。如果查询选择器匹配，更新正常执行。如果没有匹配的文档，就会插入新的文档。新文档的字段是查询选择器和目标更新文档的逻辑合并
> db.foundation.update({"entityType": 3}, {$set: {"rank": 1000}}, {upsert: true})
WriteResult({
        "nMatched" : 0,
        "nUpserted" : 1,
        "nModified" : 0,
        "_id" : ObjectId("6053dbf988ba9b13adfd8077")
})
> db.foundation.find()
{ "_id" : 1, "diamod" : 1, "fakeDiamod" : 322 }
{ "_id" : 2, "diamod" : 1 }
{ "_id" : 3, "entityType" : 1, "gaissonHero" : [ { "uid" : 1, "name" : "关羽", "hp" : 3 }, { "uid" : 1, "name" : "关心", "hp" : 12 } ] }
{ "_id" : 4, "entityType" : 2, "gaissonHero" : [ { "uid" : 1, "name" : "马超", "hp" : 3 }, { "uid" : 1, "name" : "马虎", "hp" : 12 } ], "food" : 4 }
{ "_id" : 5, "entityType" : 2, "gaissonHero" : [ { "uid" : 1, "name" : "黄忠", "hp" : 3 }, { "uid" : 1, "name" : "黄色", "hp" : 12 } ], "food" : 4 }
{ "_id" : ObjectId("6053dbf988ba9b13adfd8077"), "entityType" : 3, "rank" : 1000 }
> db.foundation.update({"entityType": 3}, {$set: {"rank": 1}}, {upsert: true})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.foundation.find()
{ "_id" : 1, "diamod" : 1, "fakeDiamod" : 322 }
{ "_id" : 2, "diamod" : 1 }
{ "_id" : 3, "entityType" : 1, "gaissonHero" : [ { "uid" : 1, "name" : "关羽", "hp" : 3 }, { "uid" : 1, "name" : "关心", "hp" : 12 } ] }
{ "_id" : 4, "entityType" : 2, "gaissonHero" : [ { "uid" : 1, "name" : "马超", "hp" : 3 }, { "uid" : 1, "name" : "马虎", "hp" : 12 } ], "food" : 4 }
{ "_id" : 5, "entityType" : 2, "gaissonHero" : [ { "uid" : 1, "name" : "黄忠", "hp" : 3 }, { "uid" : 1, "name" : "黄色", "hp" : 12 } ], "food" : 4 }
{ "_id" : ObjectId("6053dbf988ba9b13adfd8077"), "entityType" : 3, "rank" : 1 }

------ 更新操作符
$inc 可以使用$inc来增加或减少一个数值: （更新的值的类型必须是number）
> db.foundation.update({"_id": 1}, {$inc: {diamod: 2}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })

$unset 会从文档中删除提供的key
>  db.army.find()
{ "_id" : 1, "heros" : [ 1, 2, 3 ], "soldiers" : { "solderType" : 1, "cnt" : 2 }, "name" : "cheer的军队" }
> db.army.update({}, {$unset: {name: 1}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.army.find()
{ "_id" : 1, "heros" : [ 1, 2, 3 ], "soldiers" : { "solderType" : 1, "cnt" : 2 } }
> db.army.update({}, {$unset: {"soldiers.soldierType": 1}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 0 })
> db.army.find()
{ "_id" : 1, "heros" : [ 1, 2, 3 ], "soldiers" : { "solderType" : 1, "cnt" : 2 } }
> db.army.update({}, {$unset: {'soldiers.cnt': 1}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.army.find()
{ "_id" : 1, "heros" : [ 1, 2, 3 ], "soldiers" : { "solderType" : 1 } }
> db.army.update({}, {$pop: {heros: -1}})                       -- 注意，在单个数组元素上使用$unset可能无法像我们期望的那样准确的工作。它仅仅会设置元素的值为null而不是删除元素。要完全删除元素。可以看一下$pull和$pop操作符
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.army.find()
{ "_id" : 1, "heros" : [ 2, 3 ], "soldiers" : { "solderType" : 1 } }

$rename 修改key的名字
> db.foundation.update({"_id": 1}, {$rename: {'diamod': 'realdiamond'}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.foundation.find({"_id": 1})
{ "_id" : 1, "fakeDiamod" : 322, "realdiamond" : 3 }

$setOnInsert 只会在新增的时候才会写入某个值
> db.army.update({}, {$inc: {"number": 1}, $setOnInsert: {state: "free"}}, {upsert: true})
WriteResult({
        "nMatched" : 0,
        "nUpserted" : 1,
        "nModified" : 0,
        "_id" : ObjectId("6056c53f88ba9b13adfd815f")
})
> db.army.find()
{ "_id" : ObjectId("6056c53f88ba9b13adfd815f"), "number" : 1, "state" : "free" }
> db.army.update({}, {$inc: {"number": 1}, $setOnInsert: {state: "free"}}, {upsert: true})   -- 执行更新操作只会更新number
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.army.find()
{ "_id" : ObjectId("6056c53f88ba9b13adfd815f"), "number" : 2, "state" : "free" }

-- 数组更新操作符
$push 在数组后面组价值

> db.army.insert({"_id": 1, "heros": ["刘备", "张飞"]})
WriteResult({ "nInserted" : 1 })
> db.army.update({"_id": 1}, {$push: {"heros": "关于"}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.army.find()
{ "_id" : 1, "heros" : [ "刘备", "张飞", "关于" ] }

$each 如果要在一次更新里添加多个更新，则可以组合$each和$push
> db.army.find()
{ "_id" : 1, "heros" : [ "刘备", "张飞", "关于" ] }
> db.army.update({"_id": 1}, {$push: {heros: {$each: ["马超", "黄忠"]}}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.army.find()
{ "_id" : 1, "heros" : [ "刘备", "张飞", "关于", "马超", "黄忠" ] }

$slice: 其目的是方便管理经常更新的数组。当向数组添加值但是不想数组太大的时候，这个操作符非常有用、它必须与$push，$each操作符一起使用，允许用来剪短数组的大小，删除旧的值。
传递给slice的值必须是小于等于0
> db.army.find()
{ "_id" : 1, "heros" : [ "刘备", "张飞", "关于", "马超", "黄忠" ] }
> db.army.update({"_id":1}, {$push: {heros: {$each: ["诸葛亮", "黄月英"], $slice: -3}}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.army.find()
{ "_id" : 1, "heros" : [ "黄忠", "诸葛亮", "黄月英" ] } 
> db.army.update({"_id": 1}, {$push: {"heros": {$each: ["曹操", "孙权"], $slice: 0}}})   -- 0会把数组裁剪为0的大小
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.army.find()
{ "_id" : 1, "heros" : [ ] }

$sort 帮助更新数组，一般删除的时候会按照排序之后删除 $sort也是一般配合$push,$each,$slice一起使用

> db.army.find()
{ "_id" : 1, "soldiers" : [ { "cnt" : 1 }, { "cnt" : 2 }, { "cnt" : 4 }, { "cnt" : 1 } ] }
> db.army.update({"_id":1}, {$push: {soldiers: {$each: [{cnt : 3}, {cnt: 4444}], $slice: -3, $sort: {cnt : 1}}}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.army.find()
{ "_id" : 1, "soldiers" : [ { "cnt" : 3 }, { "cnt" : 4 }, { "cnt" : 4444 } ] }
> db.army.update({"_id":1}, {$push: {soldiers: {$each: [{cnt : 3}, {cnt: 1}], $slice: -3, $sort: {cnt :-1}}}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.army.find()
{ "_id" : 1, "soldiers" : [ { "cnt" : 3 }, { "cnt" : 3 }, { "cnt" : 1 } ] }

$addToSet 需要往数组添加不存在的元素的时候使用
> db.army.find()
{ "_id" : 1, "soldiers" : [ { "cnt" : 3 }, { "cnt" : 3 }, { "cnt" : 1 } ] }
> db.army.update({"_id": 1}, {$addToSet: {"soldiers": {"cnt": 4}}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.army.find()
{ "_id" : 1, "soldiers" : [ { "cnt" : 3 }, { "cnt" : 3 }, { "cnt" : 1 }, { "cnt" : 4 } ] }
> db.army.update({"_id": 1}, {$addToSet: {soldiers: {$each:[{"cnt": 1, "cnt": 2}]}}})  ------ $each一定要配合$push跟$addToSet一起使用
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.army.find()         
{ "_id" : 1, "soldiers" : [ { "cnt" : 3 }, { "cnt" : 3 }, { "cnt" : 1 }, { "cnt" : 4 }, { "cnt" : 2 } ] }

$pop 从数组中删除元素
> db.army.update({"_id": 1}, {$pop: { "soldiers": 1}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.army.find()
{ "_id" : 1, "soldiers" : [ { "cnt" : 3 }, { "cnt" : 3 }, { "cnt" : 1 }, { "cnt" : 4 } ] }
> db.army.update({"_id": 1}, {$pop: { "soldiers": -1}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.army.find()
{ "_id" : 1, "soldiers" : [ { "cnt" : 3 }, { "cnt" : 1 }, { "cnt" : 4 } ] }

$bit 按位运算
$pull pull是pop的复杂形势。使用$pull 可以通过值精确指定要删除的元素，而且他可以传递查询作为参数来选择要拉取的元素。

> db.army.update({"_id": 1}, {$pull: {"soldiers": {cnt: 3}}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.army.find()
{ "_id" : 1, "soldiers" : [ { "cnt" : 1 }, { "cnt" : 4 } ] }
> db.army.update({"_id": 1}, {$pull: {"soldiers": {$gt: {cnt : 3}}}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.army.find()
{ "_id" : 1, "soldiers" : [ { "cnt" : 1 } ] }

--- findAndModify命令的
有许多参数可以控制次命令
query -- 查询选择器，默认为{}
update -- 指定更新文档，默认为{}
remove -- 布尔值,为true则返回删除的对象，默认是false
new -- 布尔值，true就返回修改后的文档。默认是false
sort -- 指定排序的方向。
fields -- 指定值只返回的文档
upsert -- 布尔值，如果文档不存在的时候创建

-- 并发，原子性和隔离
MongoDB并发的工作原理
在MongoDb3,0版本中,wirdTiger存储引擎工作在集合级别，提供了更加强大的文档级别的锁。，其他存储引起可能提供了类似的特性
第二个优化就是针对血锁，但如果某个写操作需要长时间完成，那么所有其他的读和写操作都会被阻塞，当前的接近方案就是允许这种长时间运行的操作为其他读/写让路。当一个操作的屈服时，它会暂停，并释放锁，后面再重写启动
当我们需要某些操作不屈服，就是需要先删除后更新等需要先后顺序的操作的时候。$isolated参数可以保持操作独立，而不会让路。
> db.army.remove({}, {$isolated: true})

-- 更新性能注意事项
更新磁盘文档有三种方式
第一种更新最高效，当只更新文档里的单个值并且BSON文档大小不会改变时才发生
第二种更新是修改文档的大小和数据结构。BSON文档表示未字节数组
第三种更新是重写一个文档。如果文档扩大，但是不能满足现在磁盘空间。则不仅仅需要重写，还需要移动到新的空间里。这种移动操作如果经常发生，则会非常安规。MongoDB会通过动态调整集合分配预留空间的填充因子来优化这种文档。这以为这当一个集合中有许多文档需要文档迁移更新时，内部预留空间的填充因子会增加的。填充因此会乘以每个插入文档的大小来获取额外的空间。


-----------第8章 《索引与查询优化》
索引规则:
(1): 索引可以大大减少要处理的文档的数量。没有适当的索引，唯一满足条件的查询方式就是扫描全部文档，直到找到满足条件的查询。这通常指的是查询整个集合。
(2):唯一的单键索引将会用来处理查询。对于包含多个键的查询，包含这些键的复合索引是最好的解决方案。
(3):如果的ingredient配料上有索引，并且还有一个复合索引ingredient-name，就可以考虑删除一个索引。更具体地说，如果有一个复合索引a-b,那么a上的索引就是多余的，b上的不多余。
(4):复合索引的键值顺序很重要。

核心索引概率:
单键索引: 使用单键索引，每个索引入口对应文档索引里的单个值。
复合索引:  复合索引是每个入口由多个键值组成的单个索引。
索引效率: 虽然索引对于查询性能非常重要，但每个新的索引都需要额外维护成本。无论何时，集合里添加新的文档，每个集合的索引就必须修改以包含新的文档。还有第二个要考虑的问题，即使所有的索引都建设得恰当，也可能无法加快查询。这会在索引和数据集没有加载到RAM的时候发生。设置的索引越多，就需要越多的RAM来维护这些索引。

B-树：
B-树有两大特点非常适合作为数据库索引。第一点，方便了各种查询，包括精确匹配，范围条件查询，排序，前缀匹配，索引查询。第二点，它在添加和删除键值之后都会保持平衡。

索引类型：
唯一索引:可以确保文档里的字段为唯一。
> db.army.find()
{ "_id" : ObjectId("6056d8bbdcba674125760fc7"), "name" : 1 }
> db.army.createIndex({"heroId": 1}, {unique: true})  --创建唯一索引
{
        "createdCollectionAutomatically" : false,
        "numIndexesBefore" : 1,
        "numIndexesAfter" : 2,
        "ok" : 1
}
> db.army.insert({"heroId":1})
WriteResult({ "nInserted" : 1 })
> db.army.insert({"heroId":1})
WriteResult({
        "nInserted" : 0,
        "writeError" : {
                "code" : 11000,
                "errmsg" : "E11000 duplicate key error collection: test.army index: heroId_1 dup key: { heroId: 1.0 }"
        }
})
> 

如果在集合中需要唯一索引，最好在插入数据之前创建索引。提前创建索引，可以确保从开始就建立约束。当在包含数据的集合上创建唯一索引是，可能会出现失败，因为在集合中可能已经存在重复数据。
> db.foundation.find()
{ "_id" : 1, "fakeDiamod" : 322, "realdiamond" : 3 }
{ "_id" : 2, "diamod" : 1 }
{ "_id" : 3, "entityType" : 1, "gaissonHero" : [ { "uid" : 1, "name" : "关羽", "hp" : 3 }, { "uid" : 1, "name" : "关心", "hp" : 12 } ] }
{ "_id" : 4, "entityType" : 2, "gaissonHero" : [ { "uid" : 1, "name" : "马超", "hp" : 3 }, { "uid" : 1, "name" : "马虎", "hp" : 12 } ], "food" : 4 }
{ "_id" : 5, "entityType" : 2, "gaissonHero" : [ { "uid" : 1, "name" : "黄忠", "hp" : 3 }, { "uid" : 1, "name" : "黄色", "hp" : 12 } ], "food" : 4 }
{ "_id" : ObjectId("6053dbf988ba9b13adfd8077"), "entityType" : 3, "rank" : 1 }
> db.foundation.createIndex({entityType: 1}, {unique: true})
{
        "ok" : 0,
        "errmsg" : "Index build failed: a9a468a6-2a5b-4034-a200-e138dcb624cc: Collection test.foundation ( ace9366d-1d08-4d25-a5bf-66758073c3da ) :: caused by :: E11000 duplicate key error collection: test.foundation index: entityType_1 dup key: { entityType: null }",
        "code" : 11000,
        "codeName" : "DuplicateKey",
        "keyPattern" : {
                "entityType" : 1
        },
        "keyValue" : {
                "entityType" : null
        }
}

稀疏索引:
索引默认是密集型的。这意味着，对于索引集合中的每个文档，存在一个对应的入口，即使文档的索引键值缺失。
在两种情况下，密集索引都不是期望的。第一种，当我们想要在集合里不是每个文档中都出现的字段上建立唯一索引时候。例如我们需要users里面的name唯一的时候，但是初始化的时候又没有定义这个值。这时候，第一个插入会成功，第二个会失败
db.users.createIndex({"name": 1}, {unique: true, sparse: true})
还有一种使用稀疏索引的情况：集合中大量的文档不包含所有键值时。例如但文档里面的某个字段有一半是null的时候，这样比较低效，原因有两个: 1,首先增加所有的大小；2其次会在添加或删除null user_id的文档时需要更新索引。
> db.army.createIndex({"name": 1},{unique: true, sparse:true})
{
        "createdCollectionAutomatically" : true,
        "numIndexesBefore" : 1,
        "numIndexesAfter" : 2,
        "ok" : 1
}
> db.army.find()
> db.army.insert({"id": 1})
WriteResult({ "nInserted" : 1 })
> db.army.insert({"id": 1})
WriteResult({ "nInserted" : 1 })
> db.army.insert({"name": 1})
WriteResult({ "nInserted" : 1 })
> db.army.insert({"name": 1})
WriteResult({
        "nInserted" : 0,
        "writeError" : {
                "code" : 11000,
                "errmsg" : "E11000 duplicate key error collection: test.army index: name_1 dup key: { name: 1.0 }"
        }
})

多键索引:
几个索引字段为数组的例子。这个可以通过多键索引实现，它允许在索引里使用多个入口来连接同一个文档。MongoDB通常采用多键索引，也有一些异常。比如，对于哈希索引。无论什么时候对数组建立索引，每个数组值都会作为文档的入口。只能使用多键索引对于MongoDB对于MongoDB schema设计重要。不过创建，更新或者删除多键索引要比单键索引昂贵。

哈希索引:
MongoDB也支持哈希索引，这里的入口首先通过哈希函数来确定。这意味着哈希值决定顺序，所以文档在索引里不会彼此靠肩
db.users.createIndex({"name": "hashed"})
因为索引值是最初参数的哈希值，所以这些索引也有一些限制:
1. 等值查询相似，不支持范围查询
2. 不支持多键哈希
3. 浮点值在哈希之前转换整数，因此，4.2和4.3有相同的哈希索引。
哈希索引上的入口是均匀分布的。换句话说，哈希函数可以创建均匀性。它对于分片集合非常有用，分片索引决定文档分配到哪个片上。如果分片索引基于增长的值，那么新创建的文档会集中到单个片中。这样是非常有害的，当集合接受大量的写请求时，会产生大量的负载压力，因为只有一台机器处理这些请求。

> db.army.createIndex({name: "hashed"})
{
        "createdCollectionAutomatically" : true,
        "numIndexesBefore" : 1,
        "numIndexesAfter" : 2,
        "ok" : 1
}
> db.army.insert({"name": 1})
WriteResult({ "nInserted" : 1 })
> db.army.insert({"name": 2})
WriteResult({ "nInserted" : 1 })
> db.army.insert({"name": 3})
WriteResult({ "nInserted" : 1 })
> db.army.find()
{ "_id" : ObjectId("605cb11cb203db21e6d8431b"), "name" : 1 }
{ "_id" : ObjectId("605cb11eb203db21e6d8431c"), "name" : 2 }
{ "_id" : ObjectId("605cb122b203db21e6d8431d"), "name" : 3 }

地理索引
查询某个地点附件的文档，基于经纬度来存储每个文档。

--8.2索引管理
创建以及删除索引
> db.army.createIndex({"test":1})
{
        "createdCollectionAutomatically" : false,
        "numIndexesBefore" : 2,
        "numIndexesAfter" : 3,
        "ok" : 1
}
> db.army.createIndex({test:1})
{
        "numIndexesBefore" : 3,
        "numIndexesAfter" : 3,
        "note" : "all indexes already exist",
        "ok" : 1
}
> db.army.dropIndex({"test":1})
{ "nIndexesWas" : 3, "ok" : 1 

构建索引:
绝大部分时间，我们都想从部署到生成环境之前定义索引。这样允许随着数据的插入增量是构建索引。
但是也有两种情况，我们可能会选择事后构建索引。
1. 当我们还没有发布到生产环境时导入大量数据
2.当我们必须优化新查询时候，在现有数据集上创建索引当我们添加或者修改功能时会发生这个时间。
不管是为什么创建新索引，过程通常不愉快。对于大型数据集，构建索引需要几个小时，甚至几天。
db.users.createIndex({open: 1, close: 1})
索引的构建分为两步: 第一步，对构建索引的值进行排序。排序过的值插入B-树里的效率更高；第二步，排序后的值插入索引中的。

长时间构建索引有两个可行的解决方案：
1. 后台索引:  如果在生产环境下无法停止数据库访问，就可以指定在后台构建索引。虽然构建索引还要占用写锁，但是此过程允许其他用户读/写数据库。如果应用程序给予MongoDB的压力很大，后台索引构建就会影响性能，但是这些影响对于特定的环境时可以接受的
> db.numbers.createIndex({name: 1}, {background: true})
2. 离线索引: 后台构建索引可能还会对生产服务器造成无法接受的压力。如果这样，就需要离线构建索引了。这样通常离线复制一个新的服务器节点，然后在此服务器上创建索引，并且允许此服务器复制主服务器数据。一旦更新完毕，就可以吧此服务器作为主服务器，然后采用第二台离线服务器构建其索引的版本

备份：
不是所有的备份都支持索引，例如，你也许城市用mongdump，但是这些构建只会保存集合和索引。这意味着运行mongodump时，所有集合定义的索引只要备份过，都会重新创建恢复。所以，如果想备份索引，可能想单独备份MongoDb数据文件。
碎片整理： 如果应用对于数据库执行大量的更新和删除操作，可能会产生许多索引碎片。索引碎片最大的问题是实际空间远远大于数据需要的空间。这时候，我们可以考虑重建索引。索引碎片会导致使用更多的内存空间。我们可以通过删除并运行reIndex命令重新索引来实现。
> db.numbers.reIndex()
{
        "nIndexesWas" : 4,
        "nIndexes" : 4,
        "indexes" : [
                {
                        "v" : 2,
                        "key" : {
                                "_id" : 1
                        },
                        "name" : "_id_"
                },
                {
                        "v" : 2,
                        "key" : {
                                "nums" : 1
                        },
                        "name" : "nums_1"
                },
                {
                        "v" : 2,
                        "key" : {
                                "nums" : 1,
                                "open" : 1
                        },
                        "name" : "nums_1_open_1"
                },
                {
                        "v" : 2,
                        "key" : {
                                "name" : 1
                        },
                        "name" : "name_1",
                        "background" : true
                }
        ],
        "ok" : 1
}
重建索引要格外小心；此命令在重建期间会占用写入锁。

-- 查询优化
查询优化是指找出慢速想查询，发现问题并解决问题的过程。
导致慢查询的原因各种各样: 槽糕的应用程序架构设计，不正确的数据模型，硬件配置不足等。
1. 找出慢速查询
2.使用PROFILER分析器
PROFILER 分析器是MongoDB内置分析器，默认情况下禁用了这个工具，我们通过在MongoDB shell里输入以下命令
use test
db.setProfilingLevel(2) 
首先，选择要监控的数据库，分析的范围通常是某个数据库。把分析等级设置为2，这是最详细的级别，它会高手分析器记录每个读写操作。
db.setProfilingLevel(1, 20) 记录慢速操作耗时超时，要设置监控级别为1，传递毫秒数为第二个参数。
db.setProfilingLevel(0) 要禁用分析器，可以设置为0.
监控的结果保存在一个特殊的固定集合system.prifile里，它存储在执行setProfilingLevel命令的数据库中。
> db.system.profile.find({millis:{"$gte": 150}}).pretty()  查询所有耗时超过150ms的操作。
监控策略:
A. 使用良好监控分析器的良好方式是使用粗略设置和向下工作模式启动它。首先确保没有超过100ms查询，然后继续到75ms查询，以此类推。 就是粗略估算下问题，然后再往下找定位问题。
B. 当启用监控分析器后，我们想要监控所有的应用程序操作，这意味着测试所有应用程序的读取和写入操作。
C.要彻底分析问题，这些读写操作应该在真实的条件下执行，当数据大小，查询负载，硬件与生产环境一样时，查询效果最好。

--检查慢速查询
使用并理解explain()
> db.numbers.find({"_id": 1}).explain()
> db.numbers.find({"_id": 1}).explain("executionStats") 使用"executionStats"参数时，explain命令会显示更多信息。
> db.numbers.find({"_id": 1}).explain("executionStats")
{
        "queryPlanner" : {			-- 查询计划
                "plannerVersion" : 1,			--查询计划版本
                "namespace" : "test.numbers",		-- 要查询的集合
                "indexFilterSet" : false,		--是否使用索引
                "parsedQuery" : {			--查询条件，此处为x=1
                        "_id" : {
                                "$eq" : 1
                        }
                },
                "winningPlan" : {			--最佳执行计划
                        "stage" : "IDHACK"		--查询方式，常见的有COLLSCAN/全表扫描、IXSCAN/索引扫描、FETCH/根据索引去检索文档、SHARD_MERGE/合并分片结果、IDHACK/针对_id进行查询
                },
                "rejectedPlans" : [ ]
        },
        "executionStats" : {
                "executionSuccess" : true,		--是否执行成功
                "nReturned" : 0,			--返回的结果数
                "executionTimeMillis" : 0,		--执行耗时
                "totalKeysExamined" : 0,		--索引扫描次数
                "totalDocsExamined" : 0,		--文档扫描次数
                "executionStages" : {			--这个分类下描述执行的状态
                        "stage" : "IDHACK",
                        "nReturned" : 0,
                        "executionTimeMillisEstimate" : 0,    --预估耗时
                        "works" : 1,			--工作单元数，一个查询会分解成小的工作单元
                        "advanced" : 0,
                        "needTime" : 0,
                        "needYield" : 0,
                        "saveState" : 0,
                        "restoreState" : 0,
                        "isEOF" : 1,
                        "keysExamined" : 0,
                        "docsExamined" : 0
                }
        },
        "serverInfo" : {     --当前数据库的服务器信息
                "host" : "localhost.localdomain",
                "port" : 27017,
                "version" : "4.4.3",
                "gitVersion" : "913d6b62acfbb344dde1b116f4161360acd8fd13"
        },
        "ok" : 1
} 

db.numbers.find({"nums": 232232}).explain("executionStats")
{
        "queryPlanner" : {
                "plannerVersion" : 1,
                "namespace" : "test.numbers",
                "indexFilterSet" : false,
                "parsedQuery" : {
                        "nums" : {
                                "$eq" : 232232
                        }
                },
                "winningPlan" : {
                        "stage" : "COLLSCAN",
                        "filter" : {					--过滤条件
                                "nums" : {
                                        "$eq" : 232232
                                }
                        },
                        "direction" : "forward"				--搜索方向
                },
                "rejectedPlans" : [ ]					--拒绝的执行计划
        },
        "executionStats" : {
                "executionSuccess" : true,
                "nReturned" : 1,
                "executionTimeMillis" : 618,
                "totalKeysExamined" : 0,
                "totalDocsExamined" : 2000000,
                "executionStages" : {
                        "stage" : "COLLSCAN",
                        "filter" : {
                                "nums" : {
                                        "$eq" : 232232
                                }
                        },
                        "nReturned" : 1,
                        "executionTimeMillisEstimate" : 9,
                        "works" : 2000002,				
                        "advanced" : 1,					--优先返回的结果数
                        "needTime" : 2000000,
                        "needYield" : 0,
                        "saveState" : 2000,
                        "restoreState" : 2000,
                        "isEOF" : 1,
                        "direction" : "forward",
                        "docsExamined" : 2000000			--文档检查数目，与totalDocsExamined一致
                }
        },
        "serverInfo" : {
                "host" : "localhost.localdomain",
                "port" : 27017,
                "version" : "4.4.3",
                "gitVersion" : "913d6b62acfbb344dde1b116f4161360acd8fd13"
        },
        "ok" : 1
}

MongoDB的查询优化器：
对于给定的查询，查询优化器决定哪个索引的效率最高。要为查询选择最理性的索引，查询优化器使用了一系列相当简单的规则:
(1)避免scanAndOrder,如果查询包含排序，则尝试使用索引排序。
(2)使用有用的索引约束满足所有字段-- 尝试为查询选择器中的字段使用索引
(3)如果查询包含范围或者排序，则选择最后一个key使用的索引来帮助处理范围和排序。


> db.army.find()
{ "_id" : ObjectId("6060848c2f881ec7b4d94131"), "name" : "zcw", "age" : 1111, "nums" : 22 }
{ "_id" : ObjectId("6060848f2f881ec7b4d94132"), "name" : "zcw", "age" : 111, "nums" : 22 }
{ "_id" : ObjectId("606084932f881ec7b4d94133"), "name" : "zcw", "age" : 11, "nums" : 222 }
{ "_id" : ObjectId("606084962f881ec7b4d94134"), "name" : "zcw", "age" : 121, "nums" : 222 }
> db.army.getIndexKeys()			-- 获取所有的索引集合
[ { "_id" : 1 } ]
> db.army.createIndex({name:1})
{
        "createdCollectionAutomatically" : false,
        "numIndexesBefore" : 1,
        "numIndexesAfter" : 2,
        "ok" : 1
}
> db.army.createIndex({nums:1})
{
        "createdCollectionAutomatically" : false,
        "numIndexesBefore" : 2,
        "numIndexesAfter" : 3,
        "ok" : 1
}
> db.army.getIndexKeys()
[ { "_id" : 1 }, { "name" : 1 }, { "nums" : 1 } ]
> db.army.find({"name":1, nums: {"$gt": 2}}).explain("executionStats")
{
        "queryPlanner" : {
                "plannerVersion" : 1,
                "namespace" : "test.army",
                "indexFilterSet" : false,
                "parsedQuery" : {
                        "$and" : [
                                {
                                        "name" : {
                                                "$eq" : 1
                                        }
                                },
                                {
                                        "nums" : {
                                                "$gt" : 2
                                        }
                                }
                        ]
                },
                "winningPlan" : {
                        "stage" : "FETCH",
                        "filter" : {
                                "nums" : {
                                        "$gt" : 2
                                }
                        },
                        "inputStage" : {
                                "stage" : "IXSCAN",
                                "keyPattern" : {
                                        "name" : 1
                                },
                                "indexName" : "name_1",
                                "isMultiKey" : false,
                                "multiKeyPaths" : {
                                        "name" : [ ]
                                },
                                "isUnique" : false,
                                "isSparse" : false,
                                "isPartial" : false,
                                "indexVersion" : 2,
                                "direction" : "forward",
                                "indexBounds" : {
                                        "name" : [
                                                "[1.0, 1.0]"
                                        ]
                                }
                        }
                },
                "rejectedPlans" : [
                        {
                                "stage" : "FETCH",
                                "filter" : {
                                        "name" : {
                                                "$eq" : 1
                                        }
                                },
                                "inputStage" : {
                                        "stage" : "IXSCAN",
                                        "keyPattern" : {
                                                "nums" : 1
                                        },
                                        "indexName" : "nums_1",
                                        "isMultiKey" : false,
                                        "multiKeyPaths" : {
                                                "nums" : [ ]
                                        },
                                        "isUnique" : false,
                                        "isSparse" : false,
                                        "isPartial" : false,
                                        "indexVersion" : 2,
                                        "direction" : "forward",
                                        "indexBounds" : {
                                                "nums" : [
                                                        "(2.0, inf.0]"
                                                ]
                                        }
                                }
                        }
                ]
        },
        "executionStats" : {
                "executionSuccess" : true,
                "nReturned" : 0,
                "executionTimeMillis" : 38,
                "totalKeysExamined" : 0,
                "totalDocsExamined" : 0,
                "executionStages" : {
                        "stage" : "FETCH",
                        "filter" : {
                                "nums" : {
                                        "$gt" : 2
                                }
                        },
                        "nReturned" : 0,
                        "executionTimeMillisEstimate" : 0,
                        "works" : 2,
                        "advanced" : 0,
                        "needTime" : 0,
                        "needYield" : 0,
                        "saveState" : 1,
                        "restoreState" : 1,
                        "isEOF" : 1,
                        "docsExamined" : 0,
                        "alreadyHasObj" : 0,
                        "inputStage" : {
                                "stage" : "IXSCAN",
                                "nReturned" : 0,
                                "executionTimeMillisEstimate" : 0,
                                "works" : 1,
                                "advanced" : 0,
                                "needTime" : 0,
                                "needYield" : 0,
                                "saveState" : 1,
                                "restoreState" : 1,
                                "isEOF" : 1,
                                "keyPattern" : {
                                        "name" : 1
                                },
                                "indexName" : "name_1",
                                "isMultiKey" : false,
                                "multiKeyPaths" : {
                                        "name" : [ ]
                                },
                                "isUnique" : false,
                                "isSparse" : false,
                                "isPartial" : false,
                                "indexVersion" : 2,
                                "direction" : "forward",
                                "indexBounds" : {
                                        "name" : [
                                                "[1.0, 1.0]"
                                        ]
                                },
                                "keysExamined" : 0,
                                "seeks" : 1,
                                "dupsTested" : 0,
                                "dupsDropped" : 0
                        }
                }
        },
        "serverInfo" : {
                "host" : "localhost.localdomain",
                "port" : 27017,
                "version" : "4.4.3",
                "gitVersion" : "913d6b62acfbb344dde1b116f4161360acd8fd13"
        },
        "ok" : 1
}
--------------- 这时候创建复合索引的，扫描的表会大大减少，查询选择器使用的查询优化条件也会有所不同
>> db.army.createIndex({name:1, nums:1})
{
        "createdCollectionAutomatically" : false,
        "numIndexesBefore" : 3,
        "numIndexesAfter" : 4,
        "ok" : 1
}
> db.army.getIndexKeys()
[
        {
                "_id" : 1
        },
        {
                "name" : 1
        },
        {
                "nums" : 1
        },
        {
                "name" : 1,
                "nums" : 1
        }
]
> db.army.find({"name":1, nums: {"$gt": 2}}).explain("executionStats")
{
        "queryPlanner" : {
                "plannerVersion" : 1,
                "namespace" : "test.army",
                "indexFilterSet" : false,
                "parsedQuery" : {
                        "$and" : [
                                {
                                        "name" : {
                                                "$eq" : 1
                                        }
                                },
                                {
                                        "nums" : {
                                                "$gt" : 2
                                        }
                                }
                        ]
                },
                "winningPlan" : {
                        "stage" : "FETCH",
                        "filter" : {
                                "nums" : {
                                        "$gt" : 2
                                }
                        },
                        "inputStage" : {
                                "stage" : "IXSCAN",
                                "keyPattern" : {
                                        "name" : 1
                                },
                                "indexName" : "name_1",
                                "isMultiKey" : false,
                                "multiKeyPaths" : {
                                        "name" : [ ]
                                },
                                "isUnique" : false,
                                "isSparse" : false,
                                "isPartial" : false,
                                "indexVersion" : 2,
                                "direction" : "forward",
                                "indexBounds" : {
                                        "name" : [
                                                "[1.0, 1.0]"
                                        ]
                                }
                        }
                },
                "rejectedPlans" : [
                        {
                                "stage" : "FETCH",
                                "filter" : {
                                        "name" : {
                                                "$eq" : 1
                                        }
                                },
                                "inputStage" : {
                                        "stage" : "IXSCAN",
                                        "keyPattern" : {
                                                "nums" : 1
                                        },
                                        "indexName" : "nums_1",
                                        "isMultiKey" : false,
                                        "multiKeyPaths" : {
                                                "nums" : [ ]
                                        },
                                        "isUnique" : false,
                                        "isSparse" : false,
                                        "isPartial" : false,
                                        "indexVersion" : 2,
                                        "direction" : "forward",
                                        "indexBounds" : {
                                                "nums" : [
                                                        "(2.0, inf.0]"
                                                ]
                                        }
                                }
                        },
                        {
                                "stage" : "FETCH",
                                "inputStage" : {
                                        "stage" : "IXSCAN",
                                        "keyPattern" : {
                                                "name" : 1,
                                                "nums" : 1
                                        },
                                        "indexName" : "name_1_nums_1",
                                        "isMultiKey" : false,
                                        "multiKeyPaths" : {
                                                "name" : [ ],
                                                "nums" : [ ]
                                        },
                                        "isUnique" : false,
                                        "isSparse" : false,
                                        "isPartial" : false,
                                        "indexVersion" : 2,
                                        "direction" : "forward",
                                        "indexBounds" : {
                                                "name" : [
                                                        "[1.0, 1.0]"
                                                ],
                                                "nums" : [
                                                        "(2.0, inf.0]"
                                                ]
                                        }
                                }
                        }
                ]
        },
        "executionStats" : {
                "executionSuccess" : true,
                "nReturned" : 0,
                "executionTimeMillis" : 0,
                "totalKeysExamined" : 0,
                "totalDocsExamined" : 0,
                "executionStages" : {
                        "stage" : "FETCH",
                        "filter" : {
                                "nums" : {
                                        "$gt" : 2
                                }
                        },
                        "nReturned" : 0,
                        "executionTimeMillisEstimate" : 0,
                        "works" : 2,
                        "advanced" : 0,
                        "needTime" : 0,
                        "needYield" : 0,
                        "saveState" : 0,
                        "restoreState" : 0,
                        "isEOF" : 1,
                        "docsExamined" : 0,
                        "alreadyHasObj" : 0,
                        "inputStage" : {
                                "stage" : "IXSCAN",
                                "nReturned" : 0,
                                "executionTimeMillisEstimate" : 0,
                                "works" : 1,
                                "advanced" : 0,
                                "needTime" : 0,
                                "needYield" : 0,
                                "saveState" : 0,
                                "restoreState" : 0,
                                "isEOF" : 1,
                                "keyPattern" : {
                                        "name" : 1
                                },
                                "indexName" : "name_1",
                                "isMultiKey" : false,
                                "multiKeyPaths" : {
                                        "name" : [ ]
                                },
                                "isUnique" : false,
                                "isSparse" : false,
                                "isPartial" : false,
                                "indexVersion" : 2,
                                "direction" : "forward",
                                "indexBounds" : {
                                        "name" : [
                                                "[1.0, 1.0]"
                                        ]
                                },
                                "keysExamined" : 0,
                                "seeks" : 1,
                                "dupsTested" : 0,
                                "dupsDropped" : 0
                        }
                }
        },
        "serverInfo" : {
                "host" : "localhost.localdomain",
                "port" : 27017,
                "version" : "4.4.3",
                "gitVersion" : "913d6b62acfbb344dde1b116f4161360acd8fd13"
        },
        "ok" : 1
}

-！！！！ hint强制查询优化器来使用特定的索引
> db.army.find({name:1, nums:{"$gte":2}}).hint({nums:1}).explain()

查询计划缓存：
剩下的就是要理解查询优化器如何缓存和过期查询计划。查询模式记录了每个键的匹配类型。当一个新的查询匹配这个模式时，就会使用对应的索引。这个计划不会永久存在，优化器会在下列事件发生后悔自动过期计划。
1. 集合写入了100次
2. 集合新建或者删除了索引
3. 使用查询计划的查询做了比期望更多的工作。这里，衡量“更多的工作”用的是nscaneed的值超过了缓存的nscanned的值至少是10。]


---<第九章>文本搜索
MongoDB的文本搜索功能:
1. 基于词根分析的自动化实时索引
2.根据字段名可选分配权重
3.多语言支持
4.分词
5.精确词汇匹配
6.根据给定短语或单词排序某些结果的能力。
这些功能在为价格定义索引的时候可以用，可以让我们使用文本搜索功能而不需要吧数据库全部拷贝到整个搜索引擎中。这个方法也避免了专业搜索引擎的额外管理开销。
MongoDB提供的支持细节（非常简单）：
1. 首先，定义文本搜索需要的索引。
2.然后，再基本查询和聚合框架里使用文本搜索。

--定义文本搜索索引:
> db.army.createIndex({title:"text"},{weight: {title:10}})
{
        "ok" : 0,
        "errmsg" : "Error in specification { key: { title: \"text\" }, name: \"title_text\", weight: { title: 10.0 } } :: caused by :: The field 'weight' is not valid for an index specification. Specification: { key: { title: \"text\" }, name: \"title_text\", weight: { title: 10.0 } }",
        "code" : 197,
        "codeName" : "InvalidIndexSpecificationOption"
}
> db.army.createIndex({title:"text"},{weights: {title:10}})
{
        "createdCollectionAutomatically" : true,
        "numIndexesBefore" : 1,
        "numIndexesAfter" : 2,
        "ok" : 1
}
> db.army.getIndexKeys()
[ { "_id" : 1 }, { "_fts" : "text", "_ftsx" : 1 } ]
索引字段后制定text, 而不是1或者-1.可以为文本索引指定任意多个字段，而且所有的字段都会想单个字段一样被搜索。每个集合只有一个文本搜索。但是它可以为任意多个字段建立索引。

db.armys.stats)() // 展示集合的书狙
{
        "ns" : "test.army",
        "size" : 0, / -- 集合的大小
        "count" : 0,
        "storageSize" : 4096,
        "freeStorageSize" : 0,
        "capped" : false,
        "nindexes" : 2,
        "indexBuilds" : [ ],
        "totalIndexSize" : 8192,
        "totalSize" : 12288,
        "indexSizes" : {		--索引的大小
                "_id_" : 4096,
                "title_text" : 4096    -- 文本索引的大小
        },
        "scaleFactor" : 1,
        "ok" : 1
}
索引的大小比集合的大小，通常正常。索引必须包含集合文档中的每个唯一的词根单词。而且还有指向被建立索引的文档。
另外一个需要注意的问题是索引的名字，MongoDB命令空间的最大长度时123字节。如果索引的文本字段比较多，就很有可能超过123个字节的限制。
> db.army.createIndex({"$**":'text'},{weights: {title: 10}})     -- 文本搜索索引页有个专门的通配字段名称:"$**"。 这个名字表示要匹配任意字段中包含的字符串。因此，可以避免123个字节的限制。
{
        "createdCollectionAutomatically" : true,
        "numIndexesBefore" : 1,
        "numIndexesAfter" : 2,
        "ok" : 1
}
> db.army.getIndexKeys()
[ { "_id" : 1 }, { "_fts" : "text", "_ftsx" : 1 } ]

--文本搜索
> db.books.find()
{ "_id" : ObjectId("606ae2ba8c82d2c8d767b667"), "author" : "zcw", "name" : "create" }
{ "_id" : ObjectId("606ae2bc8c82d2c8d767b668"), "author" : "zcw", "name" : "creates" }
{ "_id" : ObjectId("606ae2bf8c82d2c8d767b669"), "author" : "zcw", "name" : "created" }
{ "_id" : ObjectId("606ae2c58c82d2c8d767b66a"), "author" : "zcw", "name" : "created by aaa" }
{ "_id" : ObjectId("606ae2ca8c82d2c8d767b66b"), "author" : "zcw", "name" : "update by aaa" }
{ "_id" : ObjectId("606ae2d08c82d2c8d767b66c"), "author" : "zcw", "name" : "updated" }
{ "_id" : ObjectId("606ae3158c82d2c8d767b66d"), "author" : "zcw", "name" : "create by MongoDb" }
{ "_id" : ObjectId("606ae31f8c82d2c8d767b66e"), "author" : "zcw", "name" : "create by MongoDbs" }
{ "_id" : ObjectId("606ae3228c82d2c8d767b66f"), "author" : "zcw", "name" : "create by MongoDbs2" }
> db.books.find({$text: {$search: "create in MongoDb"}})		
$text定义查询为文本搜索，$search参数定义搜索使用的字符串
--文本查询过程
搜索的字符串被分割为多个单词。分词被删除，剩余的单词提取词根，然后MongoDB使用文本搜索执行搜索。
1. create in MOngoDb 被分解为 'create' 'in' 'MongoDB'
2. 删除分词 'in'
3. 使用索引查询包含词根'create' or 'MongoDB'的所有文档
{ "_id" : ObjectId("606ae2bf8c82d2c8d767b669"), "author" : "zcw", "name" : "created" }
{ "_id" : ObjectId("606ae2bc8c82d2c8d767b668"), "author" : "zcw", "name" : "creates" }
{ "_id" : ObjectId("606ae2ba8c82d2c8d767b667"), "author" : "zcw", "name" : "create" }
{ "_id" : ObjectId("606ae3228c82d2c8d767b66f"), "author" : "zcw", "name" : "create by MongoDbs2" }
{ "_id" : ObjectId("606ae31f8c82d2c8d767b66e"), "author" : "zcw", "name" : "create by MongoDbs" }
{ "_id" : ObjectId("606ae3158c82d2c8d767b66d"), "author" : "zcw", "name" : "create by MongoDb" }
{ "_id" : ObjectId("606ae2c58c82d2c8d767b66a"), "author" : "zcw", "name" : "created by aaa" }
> db.books.find({$text: {$search: "creates"}})
-- 文本查询的过程
creates单词的词根是create
MongoDB使用索引快速查询包含词根actions的全部文档
{ "_id" : ObjectId("606ae2bf8c82d2c8d767b669"), "author" : "zcw", "name" : "created" }
{ "_id" : ObjectId("606ae2bc8c82d2c8d767b668"), "author" : "zcw", "name" : "creates" }
{ "_id" : ObjectId("606ae2ba8c82d2c8d767b667"), "author" : "zcw", "name" : "create" }
{ "_id" : ObjectId("606ae3228c82d2c8d767b66f"), "author" : "zcw", "name" : "create by MongoDbs2" }
{ "_id" : ObjectId("606ae31f8c82d2c8d767b66e"), "author" : "zcw", "name" : "create by MongoDbs" }
{ "_id" : ObjectId("606ae3158c82d2c8d767b66d"), "author" : "zcw", "name" : "create by MongoDb" }
{ "_id" : ObjectId("606ae2c58c82d2c8d767b66a"), "author" : "zcw", "name" : "created by aaa" } 
-- 使用双引号包含搜索单词"MongoDB"，它的意思是单词必须包括在结果文档里
> db.books.find({$text: {$search: 'create in "MongoDB"'}})
{ "_id" : ObjectId("606ae3228c82d2c8d767b66f"), "author" : "zcw", "name" : "create by MongoDbs2" }
{ "_id" : ObjectId("606ae31f8c82d2c8d767b66e"), "author" : "zcw", "name" : "create by MongoDbs" }
{ "_id" : ObjectId("606ae3158c82d2c8d767b66d"), "author" : "zcw", "name" : "create by MongoDb" }
-- 使用双引号，也可以精确匹配短语，
> db.books.find({$text: {$search: '"create by"'}})
{ "_id" : ObjectId("606ae3228c82d2c8d767b66f"), "author" : "zcw", "name" : "create by MongoDbs2" }
{ "_id" : ObjectId("606ae31f8c82d2c8d767b66e"), "author" : "zcw", "name" : "create by MongoDbs" }
{ "_id" : ObjectId("606ae3158c82d2c8d767b66d"), "author" : "zcw", "name" : "create by MongoDb" }
--！！！！注意精确匹配不会区分大小写进行比较，但它会删除分词，但是不会对分词分析词根
此处"created by" 会分析称为"created"但是不会对分析成词根"create"
> db.books.find({$text: {$search: '"created by"'}})
{ "_id" : ObjectId("606ae2c58c82d2c8d767b66a"), "author" : "zcw", "name" : "created by aaa" }
要使用单词排序文档的，可以在该单词前面加上"-"号即可。
> db.books.find({$text: {$search: "create "}})
{ "_id" : ObjectId("606ae2bf8c82d2c8d767b669"), "author" : "zcw", "name" : "created" }
{ "_id" : ObjectId("606ae2bc8c82d2c8d767b668"), "author" : "zcw", "name" : "creates" }
{ "_id" : ObjectId("606ae2ba8c82d2c8d767b667"), "author" : "zcw", "name" : "create" }
{ "_id" : ObjectId("606ae3228c82d2c8d767b66f"), "author" : "zcw", "name" : "create by MongoDbs2" }
{ "_id" : ObjectId("606ae31f8c82d2c8d767b66e"), "author" : "zcw", "name" : "create by MongoDbs" }
{ "_id" : ObjectId("606ae3158c82d2c8d767b66d"), "author" : "zcw", "name" : "create by MongoDb" }
{ "_id" : ObjectId("606ae2c58c82d2c8d767b66a"), "author" : "zcw", "name" : "created by aaa" }
> db.books.find({$text: {$search: "create -MongoDb"}})
{ "_id" : ObjectId("606ae2bf8c82d2c8d767b669"), "author" : "zcw", "name" : "created" }
{ "_id" : ObjectId("606ae2bc8c82d2c8d767b668"), "author" : "zcw", "name" : "creates" }
{ "_id" : ObjectId("606ae2ba8c82d2c8d767b667"), "author" : "zcw", "name" : "create" }
{ "_id" : ObjectId("606ae3228c82d2c8d767b66f"), "author" : "zcw", "name" : "create by MongoDbs2" }
{ "_id" : ObjectId("606ae2c58c82d2c8d767b66a"), "author" : "zcw", "name" : "created by aaa" }
文本搜索也可以跟其他搜索一样的查询，但是组合文本搜索条件有一些限制
1. 不允许多键组合索引
2. 不允许地理位置组合索引
3. 如果查询表达式包含$text,无法使用hint
4. 排序操作无法从文本索引获取排序顺序
> db.books.find()
{ "_id" : ObjectId("606ae2ba8c82d2c8d767b667"), "author" : "zcw", "name" : "create" }
{ "_id" : ObjectId("606ae2bc8c82d2c8d767b668"), "author" : "zcw", "name" : "creates" }
{ "_id" : ObjectId("606ae2bf8c82d2c8d767b669"), "author" : "zcw", "name" : "created" }
{ "_id" : ObjectId("606ae2c58c82d2c8d767b66a"), "author" : "zcw", "name" : "created by aaa" }
{ "_id" : ObjectId("606ae2ca8c82d2c8d767b66b"), "author" : "zcw", "name" : "update by aaa" }
{ "_id" : ObjectId("606ae2d08c82d2c8d767b66c"), "author" : "zcw", "name" : "updated" }
{ "_id" : ObjectId("606ae3158c82d2c8d767b66d"), "author" : "zcw", "name" : "create by MongoDb" }
{ "_id" : ObjectId("606ae31f8c82d2c8d767b66e"), "author" : "zcw", "name" : "create by MongoDbs" }
{ "_id" : ObjectId("606ae3228c82d2c8d767b66f"), "author" : "zcw", "name" : "create by MongoDbs2" }
{ "_id" : ObjectId("606ae4c08c82d2c8d767b670"), "name" : "MonogDb" }
{ "_id" : ObjectId("606aead78c82d2c8d767b671"), "author" : "xx", "name" : "created by " }
> db.books.find({$text:{$search: "create"}, "author": "xx"})
{ "_id" : ObjectId("606aead78c82d2c8d767b671"), "author" : "xx", "name" : "created by " }
> db.books.find({$text:{$search: "create"}})
{ "_id" : ObjectId("606aead78c82d2c8d767b671"), "author" : "xx", "name" : "created by " }
{ "_id" : ObjectId("606ae2bf8c82d2c8d767b669"), "author" : "zcw", "name" : "created" }
{ "_id" : ObjectId("606ae2bc8c82d2c8d767b668"), "author" : "zcw", "name" : "creates" }
{ "_id" : ObjectId("606ae2ba8c82d2c8d767b667"), "author" : "zcw", "name" : "create" }
{ "_id" : ObjectId("606ae3228c82d2c8d767b66f"), "author" : "zcw", "name" : "create by MongoDbs2" }
{ "_id" : ObjectId("606ae31f8c82d2c8d767b66e"), "author" : "zcw", "name" : "create by MongoDbs" }
{ "_id" : ObjectId("606ae3158c82d2c8d767b66d"), "author" : "zcw", "name" : "create by MongoDb" }
{ "_id" : ObjectId("606ae2c58c82d2c8d767b66a"), "author" : "zcw", "name" : "created by aaa" }
文本搜索分数:
> db.boosk.createIndex({"name": "text", "author": "text"}, {weights: {"name":10}})
{
        "createdCollectionAutomatically" : true,
        "numIndexesBefore" : 1,
        "numIndexesAfter" : 2,
        "ok" : 1
}
文本搜索分数提供一个数组，表示文档的相关性，这个数值依据关键字在文档中出现的次数而定，评分也使用了创建索引是分配给不同字段的权重. 要显示分数可以投影里面使用{score: {$meta: score}},score可以随意命名。
> db.boosk.find()"
{ "_id" : ObjectId("606aee9d8c82d2c8d767b672"), "author" : "zcw", "name" : "create " }
{ "_id" : ObjectId("606aeea18c82d2c8d767b673"), "author" : "zcw", "name" : "created " }
{ "_id" : ObjectId("606aeea38c82d2c8d767b674"), "author" : "zcw", "name" : "creates " }
{ "_id" : ObjectId("606aeea98c82d2c8d767b675"), "author" : "zcw1", "name" : "creates " }
{ "_id" : ObjectId("606aeead8c82d2c8d767b676"), "author" : "zcw1", "name" : "update" }
{ "_id" : ObjectId("606aeeae8c82d2c8d767b677"), "author" : "zcw1", "name" : "updates" }
{ "_id" : ObjectId("606aeeb38c82d2c8d767b678"), "author" : "zcw2", "name" : "updated" }
{ "_id" : ObjectId("606aeebc8c82d2c8d767b679"), "author" : "zcw2" }
> db.boosk.find({$text: {$search: "zcw"}}, {score: {$meta: "textScore"}})
{ "_id" : ObjectId("606aee9d8c82d2c8d767b672"), "author" : "zcw", "name" : "create ", "score" : 1.1 }
{ "_id" : ObjectId("606aeea18c82d2c8d767b673"), "author" : "zcw", "name" : "created ", "score" : 1.1 }
{ "_id" : ObjectId("606aeea38c82d2c8d767b674"), "author" : "zcw", "name" : "creates ", "score" : 1.1 }
> db.boosk.find({$text: {$search: "zcw2"}}, {score: {$meta: "textScore"}})
{ "_id" : ObjectId("606aeeb38c82d2c8d767b678"), "author" : "zcw2", "name" : "updated", "score" : 1.1 }
{ "_id" : ObjectId("606aeebc8c82d2c8d767b679"), "author" : "zcw2", "score" : 1.1 }
-- 根据相关性对结果进行排序，其实现方式与上一个例子的一样。事实上，要根据文本搜索分数排序。就必须在find的投影规定里包含$meat函数，但是投影不一定要指定你需要显示的字段，也会给你显示匹配文档里面的所有字段。
> db.boosk.find({$text: {$search : "zcw"}}, {score: {$meta: "textScore"}}).sort({score: {$meta: "textScore"}})
{ "_id" : ObjectId("606aee9d8c82d2c8d767b672"), "author" : "zcw", "name" : "create ", "score" : 1.1 }
{ "_id" : ObjectId("606aeea18c82d2c8d767b673"), "author" : "zcw", "name" : "created ", "score" : 1.1 }
{ "_id" : ObjectId("606aeea38c82d2c8d767b674"), "author" : "zcw", "name" : "creates ", "score" : 1.1 }

--- 聚合框架文本搜索
> db.boosk.aggregate([
... {$match: {$text: {$search: "zcw"}}},
... {$project: {name:1, author:1, score:{$meta: "textScore"}}},
... {$sort: {score:1}},])
{ "_id" : ObjectId("606aee9d8c82d2c8d767b672"), "author" : "zcw", "name" : "create ", "score" : 1.1 }
{ "_id" : ObjectId("606aeea18c82d2c8d767b673"), "author" : "zcw", "name" : "created ", "score" : 1.1 }
{ "_id" : ObjectId("606aeea38c82d2c8d767b674"), "author" : "zcw", "name" : "creates ", "score" : 1.1 }
聚合框架使用$text搜索，有一些限制:
1. 使用$text函数的$match操作符必须是管道里的第一个操作，而且必须跟着他的$meta: "textScore"操作符
2.$text函数只能在管道里 出现一次
3.$text函数不能与$or或者$not一起使用

--文本搜索语言
MongoDB文本搜索的强大功能的依赖于词根处理机制。搜索action与搜索actions结果一样，因为它们有相同的词根。但是词根的处理语言相关。
MongoDB无法识别负数或者其他没有词根处理的非英语语言，除非我们告诉MongoDB使用来哪种语言
有三个途径可以告诉我们MOngoDB使用了的河何种语言：1
1. 索引中--可以为集合指定默认语言
> db.books.createIndex({"text": "text"}, {default_language :"french"})
{
        "createdCollectionAutomatically" : true,
        "numIndexesBefore" : 1,
        "numIndexesAfter" : 2,
        "ok" : 1
}

> db.books.getIndexes()
[
        {
                "v" : 2,
                "key" : {
                        "_id" : 1
                },
                "name" : "_id_"
        },
        {
                "v" : 2,
                "key" : {
                        "_fts" : "text",
                        "_ftsx" : 1
                },
                "name" : "text_text",
                "default_language" : "french",
                "weights" : {
                        "text" : 1
                },
                "language_override" : "language",  、 -- 可以查看到默认索引文件语言是发育
                "textIndexVersion" : 3
        }
]
> 
2. 插入文档时，我们可以重写某个文档或字段默认语言，告诉MongoDB和索引指定默认语言不同
> db.books.insert({"text": "hi", language: "french"})
3.当find()或aggregate()执行文本搜索时，可以告诉MOngoDB搜索使用的语言。
> db.books.find({$text: {$search:"hi", $language: "french"}})

--《第十章》 WiredTiger与可拔插存储
应用程序的接口(API)是一组相对严格的构建软件应用使用的例程，协议和工具。
存储引擎是数据库和硬件直接的借口。存储引擎不会改变shell或驱动里执行的查询，它也不会再集群级别干扰MongoDB.但是存储引擎影响如何从磁盘写入，删除和读取数据，还有存储数据使用的数据结构。
可拔插存储引擎API允许第三方为MongoDB开发存储引擎。
MongoDB仍然在使用MMAPv1存储引擎作为默认引擎，但是存储引擎有一个缺点，随着数据的增长它会快速消耗大量的磁盘空间，每次预分配2GB的增长空间。

-- WiredTiger
WiredTiger是一款高性能，可升缩的，开源的数据存储引擎。在使用WiredTiger之前要确保系统是64位系统。
MongoDB配置文件的中，可以设置wiredTiger使用何种压缩器压缩集合数据，有三种数据:none,snappy,zlib.默认是snappy
Zlib和snappy都是压缩算法。前者是DEFLATE压缩算法的抽象，它是LZ77算法的一个变种，而LZ77使用霍夫曼编码。Snappy由Google开发，是个更中高级的解决方案。
无压缩模式WiredTiger比MMAPv1引擎的MongoDB少用15%的磁盘（测试结果），如果加入压缩（snappy等）会更少一点。

--WiredTiger和MMAPv1的对比:
从本章的测试结果可以得出结论，WiredTiger可以从的磁盘使用中获取更多的收益。对于小规模应用，非常关注资源的使用，这是决定性因素，而且我们应该使用压缩版本的WiredTiger。Zlib版本可以获得最好的性能和开销比率。对于不关注存储开销的应用系统，无压缩模式的WiredTiger存储引擎配置是最佳的选择。如果需要压缩，可以使用snappy压缩算法，它会比zlib配置获得稍微好点的速度。

---------------<第11章: 复制>
复制是绝大多数数据库管理系统的中心服务，因为一个不可避免的事实是发生故障。
复制是跨多个MongoDB服务器（节点）分布和维护数据的方法。MongoDB可以吧数据从一个节点复制到其他节点并在修改时进行同步。这种类型的复制通过一个叫可复制的机制提供。集群中的节点配置为自动同步数据，并且在服务器出错时自动灾备。
当然，理解复制的缺点也是非常重要。更重要的是回滚机制。在可复制集群里，数据并非真正地被提交，直到它被写入大多数集群的节点中，这指的是50%上的服务器。
重点注意的是，虽然可复制集群是冗余的，但是它无法取代备份机制。备份是过去某个时间点上数据库数据的快照，可复制集群通常是最新的。有些时候数据集太大，可能导致备份不太符合实际。
复制首先是为冗余设计的。它可以确保从节点与主节点的数据同步。这些复制节点可以和主节点位于一个数据中心或者为了安全可以分布于其他数据中心。复制是异步的，任何网络延迟和分区都不影响主节点的性能。作为另外一个种形式的冗余，复制节点也可以延迟某个固定的时间后执行。这防止为了用户无意间删除集合或者应用程序与数据库冲突的情况。 另外一种情况的使用情况是备份。最后，复制可以允许我们在从节点上平衡读/写压力。
可复制集群在以下情况无能为力：
1. 现有硬件无法处理工作负荷
2.写入和读取的比例超过50%。
3.应用程序需要一致性读取。

-- 可复制集
《安装》:
可复制集推荐使用的最小配置包含三个节点，因为在可复制集里如果只有两个节点，那么一旦主节点垮掉，就无法进行多数投票表决。在三个成员的可复制集里可以包含三个存储数据的节点服务器，也可以是两个数据存储服务器加上一个裁判服务器。主节点是集群里唯一接受写入操作的服务器。可复制集群成员通过一个叫做“选举”的过程来投票选出新成员。如果主节点不可用，选举机制可以在不需要人为参与的情况下选择新的主节点，允许正常的操作继续进行。不行的是，如果可复制集中的大多数节点无法访问或者不可用，集群就无法接受写入并且所有成员都会变成只读。如果在网络分区中的节点数据相同，就可以考虑加入一个裁判节点。此时，裁判会维护公平，保证集合正常选择出新的主节点

1. 创建每个节点的数据目录文件夹开始
[root@localhost ~]# mkdir ~/node1
[root@localhost ~]# mkdir ~/node2
[root@localhost ~]# mkdir ~/arbiter
2.启动每个mongod实例
mongod --replSet myapp --dbpath ~/node1 --port 40000
mongod --replSet myapp --dbpath ~/node2 --port 40001
mongod --replSet myapp --dbpath ~/arbiter --port 40002
我们要启动的mongod实例属于myapp集群，并且在不同的端口上启动。
3. 启动主节点的
mongod --port 40000
然后运行rs.initiate()
-- 添加两个服务器节点
rs.add("localhost:40001")
rs.add("localhost:40002", {arbiterOnly:true})
rs.addArb("localhost:40002") -- 除了上面，另外一种添加裁判节点的方法
db.isMaster() --  查看可复制集群的简要信息
{
        "topologyVersion" : {
                "processId" : ObjectId("607abf0af069a57de998b39c"),
                "counter" : NumberLong(8)
        },
        "hosts" : [
                "localhost:40000",
                "localhost:40001"
        ],
        "arbiters" : [
                "localhost:40002"
        ],
        "setName" : "myapp",
        "setVersion" : 3,
        "ismaster" : true,
        "secondary" : false,
        "primary" : "localhost:40000",
        "me" : "localhost:40000",
        "electionId" : ObjectId("7fffffff0000000000000001"),
        "lastWrite" : {
                "opTime" : {
                        "ts" : Timestamp(1618657609, 1),
                        "t" : NumberLong(1)
                },
                "lastWriteDate" : ISODate("2021-04-17T11:06:49Z"),
                "majorityOpTime" : {
                        "ts" : Timestamp(1618657609, 1),
                        "t" : NumberLong(1)
                },
                "majorityWriteDate" : ISODate("2021-04-17T11:06:49Z")
        },
        "maxBsonObjectSize" : 16777216,
        "maxMessageSizeBytes" : 48000000,
        "maxWriteBatchSize" : 100000,
        "localTime" : ISODate("2021-04-17T11:06:59.391Z"),
        "logicalSessionTimeoutMinutes" : 30,
        "connectionId" : 1,
        "minWireVersion" : 0,
        "maxWireVersion" : 9,
        "readOnly" : false,
        "ok" : 1,
        "$clusterTime" : {
                "clusterTime" : Timestamp(1618657609, 1),
                "signature" : {
                        "hash" : BinData(0,"AAAAAAAAAAAAAAAAAAAAAAAAAAA="),
                        "keyId" : NumberLong(0)
                }
        },
        "operationTime" : Timestamp(1618657609, 1)
}
rs.status() -- 查看集群的更详细信息
1.查看可复制集群是否的正常工作
mongo --port 40000 到主节点插入数据
show dbs
db.createCollections("hi")
db.hi.insertone({"hello"}

mongo --port 40001
rs.secondaryOk() --~！！！！！ 注意，默认情况下，MOngoDB会阻止对于从服务器的查询，因为数据可能比主节点慢。所以必须通过在从节点的shell运行rs.secondaryOk()命令来允许读取操作
2. 测试是不是能主节点挂掉，能不能正常切换到从节点上
use admin
db.shutdownServer()
再次查看rs.status（） 会发现从服务器变成了                        "stateStr" : "PRIMARY", 变成了主服务器

--可复制集群工作原理:
可复制集群的两个基本的机制: oplog和heartbeat。oplog允许复制数据，heartbeat监控并促发灾备。
MongoDB的复制机制依赖oplog。oplog是个固定集合，它存在与每个复制节点的local数据库里，而且记录了所有数据变化。每次客户端写入主节点的数据，包含足够重生信息的项目就会添加到主节点的oplog中。一旦写入的数据被复制到某个从节点，从节点的oplog也会存储这个写入请求的记录。每个oplog项目通过BSON的时间戳来区分，并且所有的从节点的使用时间戳来跟踪它们应用的最新项目。
--local数据库中的数据在本地节点被认为是唯一的，而且不能重复。
myapp:PRIMARY> use local
switched to db local
myapp:PRIMARY> show collections
oplog.rs				-- 这就是存储oplog的地方
replset.election
replset.initialSyncId
replset.minvalid			-- 包含可复制集群成员最初的同步信息
replset.oplogTruncateAfterPoint
startup_log
system.replset			-- 存储了可复制集的配置文档。
system.rollback.id
-- 查询一条插入操作
myapp:PRIMARY> db.oplog.rs.findOne({"op": "i"})
{
        "op" : "i",					-- op字段指定的操作代码。它可以告诉从节点oplog项目表示的操作。
        "ns" : "test.hi",					-- 数据库和集合
        "ui" : UUID("144ff579-f38c-4ec8-be04-b48dc1082ef4"),
        "o" : {					-- 表示查询操作包含了一个查询文档的副本。
                "_id" : ObjectId("607ac266ea866542e33fdeb6"),
                "hello" : "cheer"
        },
        "ts" : Timestamp(1618657894, 1),			-- 项目的BSON时间戳，包含2个部分：第一个部分表示从纪元开始的描述，第二部分表示计数器值。
        "t" : NumberLong(1),
        "wall" : ISODate("2021-04-17T11:11:34.813Z"),
        "v" : NumberLong(2)
}
当我们查看oplog项目是，可能会注意到影响多个文档的操作被单独记录日志。对于多个更新或者多个删除，每个受影响的文档都会单独创建oplog文档。
myapp:PRIMARY> db.hi.find()
{ "_id" : ObjectId("607ac266ea866542e33fdeb6"), "hello" : "jilao", "nohello" : "meinv" }
{ "_id" : ObjectId("607ad49df644671641e32f67"), "hello" : "cheer1", "nohello" : "meinv" }
{ "_id" : ObjectId("607ad49ff644671641e32f68"), "hello" : "cheer2", "nohello" : "meinv" }
myapp:PRIMARY> show collections
hi
myapp:PRIMARY> db.hi.drop()
true
myapp:PRIMARY> use locak
switched to db locak
myapp:PRIMARY> use local
switched to db local
myapp:PRIMARY> db.oplog.rs.find({"op": "d"}).pretty()
{
        "op" : "d",
        "ns" : "config.system.sessions",
        "ui" : UUID("006f00fe-9b3e-4866-b446-b460956faef8"),
        "o" : {
                "_id" : {
                        "id" : UUID("52536eae-eee1-43a1-b083-9081015c8212"),
                        "uid" : BinData(0,"47DEQpj8HBSa+/TImW+5JCeuQeRkm5NMpJWZG3hSuFU=")
                }
        },
        "ts" : Timestamp(1618660085, 1),
        "t" : NumberLong(2),
        "wall" : ISODate("2021-04-17T11:48:05.087Z"),
        "v" : NumberLong(2)
}
{
        "op" : "d",
        "ns" : "config.system.sessions",
        "ui" : UUID("006f00fe-9b3e-4866-b446-b460956faef8"),
        "o" : {
                "_id" : {
                        "id" : UUID("f0f0aedc-dc22-4a66-8337-5b5ed0f17a7b"),
                        "uid" : BinData(0,"47DEQpj8HBSa+/TImW+5JCeuQeRkm5NMpJWZG3hSuFU=")
                }
        },
        "ts" : Timestamp(1618660145, 1),
        "t" : NumberLong(2),
        "wall" : ISODate("2021-04-17T11:49:05.089Z"),
        "v" : NumberLong(2)
}
理解复制机制的最后一点是，从节点跟踪自己的oplog的步骤。 一卡死，写操作会被记录并添加到主节点的oplog里。同时，所有的从节点都会复制主节点的oplog.当某个从节点装备更新自己的数据时，它会做三件事。首先，它会查看自己oplog里最新记录的时间戳，然后，它会查询主节点的oplog，查询所有时间戳大于自己当前时间戳的oplog记录。最后它写入数据，并添加每个操作日志到自己的oplog里。这意味着，假如出现故障，任意提升为主节点的从节点都会有一个oplog。
从节点使用长轮训来立即应用从主节点复制的oplog记录。长轮训意味着从节点向主节点发送了个的长请求。当主节点接受修改时，它会立即响应等待的请求。因此，从节点将几乎做到的实时更新。
--心跳和故障转移
可复制集便于实现选举和灾备，默认情况下，每个可复制集成员会每隔2秒ping一次索引的其他成员。这样系统就可以判断自己的健康状态。
rs.status()  里面的“”member“.health: 查看成员的状态1表示健康，0 表示无应答。
有一些特殊情况，从节点和裁判都被杀死的情况，选中的主节点还在，但是没有其他节点--最初的节点只有一个是健康状态。此时，主节点会降级为从节点。这是因为如果是网络分区等原因导致心跳失败，则其他节点将会仍然在线。如果裁判和从节点仍然正常工作，并且可以看到彼此，则根据大多数原则，剩余的从节点会变成主节点。如果主节点不让位，那么就会有两个主节点的问题。
--管理
对于所有自动化功能，可复制集包含一些潜在的复杂配置参数。在下面的内容里。
根据的上面创建实例	
mongod --replSet myapp --dbpath ~/node1 --port 40000
mongod --replSet myapp --dbpath ~/node2 --port 40001
mongod --replSet myapp --dbpath ~/arbiter --port 40002
-- 配置集群数据
> config = {_id: "myapp", members : []}
{ "_id" : "myapp", "members" : [ ] }
> config.members.push({_id: 0, host:"localhost:40000"})
1
> config.members.push({_id: 1, host:"localhost:40001"})
2
> config.members.push({_id: 2, host:"localhost:40002", arbiterOnly: true})
3
> rs.initiate(config) -- 可以吧文档作为第一个参数传递给rs.initiate() 来初始化可复制集合。
理论上此配置文档上包含一个_id,它存储的是可复制集的名字。一个指定3~50个成员的数组，一个指定全局设置的子文档。这个文档需要一个_id来匹配可复制集的名字。初始命令将会检验每个使用replSet启动的成员节点。每个可复制集members需要一个_id,这个_id由从0开始的自增整数组成。另外还需要一个host字段存储主机名和可选端口字段。
也可以用下面来启动可复制集
myapp:PRIMARY> use admin
switched to db admin
myapp:PRIMARY> db.runCommand({replSetInitiate:config})
一旦初始化，每个集合成员都存储这个配置的副本到本地local数据的system.replset集合里。
myapp:PRIMARY> use local
switched to db local
myapp:PRIMARY> show collections
oplog.rs
replset.election
replset.initialSyncId
replset.minvalid
replset.oplogTruncateAfterPoint
startup_log
system.replset
system.rollback.id
myapp:PRIMARY> db.system.replset.find()
{ "_id" : "myapp", "version" : 1, "term" : 2, "protocolVersion" : NumberLong(1), "writeConcernMajorityJournalDefault" : true, "members" : [ { "_id" : 0, "host" : "localhost:40000", "arbiterOnly" : false, "buildIndexes" : true, "hidden" : false, "priority" : 1, "tags" : {  }, "slaveDelay" : NumberLong(0), "votes" : 1 } ], "settings" : { "chainingAllowed" : true, "heartbeatIntervalMillis" : 2000, "heartbeatTimeoutSecs" : 10, "electionTimeoutMillis" : 10000, "catchUpTimeoutMillis" : -1, "catchUpTakeoverDelayMillis" : 30000, "getLastErrorModes" : {  }, "getLastErrorDefaults" : { "w" : 1, "wtimeout" : 0 }, "replicaSetId" : ObjectId("607af6bc3135ca8ee34e0719") } }
myapp:PRIMARY> db.system.replset.find().pretty()
{
        "_id" : "myapp",
        "version" : 1,    -- 可以查看到此文档有个版本号
        "term" : 2,
        "protocolVersion" : NumberLong(1),
        "writeConcernMajorityJournalDefault" : true,
        "members" : [
                {
                        "_id" : 0,
                        "host" : "localhost:40000",
                        "arbiterOnly" : false,
                        "buildIndexes" : true,
                        "hidden" : false,
                        "priority" : 1,
                        "tags" : {

                        },
                        "slaveDelay" : NumberLong(0),
                        "votes" : 1
                }
        ],
        "settings" : {
                "chainingAllowed" : true,
                "heartbeatIntervalMillis" : 2000,
                "heartbeatTimeoutSecs" : 10,
                "electionTimeoutMillis" : 10000,
                "catchUpTimeoutMillis" : -1,
                "catchUpTakeoverDelayMillis" : 30000,
                "getLastErrorModes" : {

                },
                "getLastErrorDefaults" : {
                        "w" : 1,
                        "wtimeout" : 0
                },
                "replicaSetId" : ObjectId("607af6bc3135ca8ee34e0719")
        }
}

--  rs.conf() 访问当前可复制集群的配置
记住，每当重新配置可复制集，都会导致选举新的主节点，所有的客户端都会关闭。这样可以确保客户端不会写数据到从节点上。


myapp:SECONDARY> db.system.replset.find().pretty()
{
        "_id" : "myapp",
        "version" : 3,
        "term" : 2,
        "protocolVersion" : NumberLong(1),
        "writeConcernMajorityJournalDefault" : true,
        "members" : [
                {
	配置文档参数:
	        "_id" : 0, ----------（必备）唯一的自增整数，用来表示成员Id,从0开始，而且必须递增=
                        "host" : "localhost:40000",-------（必备）存储主机的名字和端口，
                        "arbiterOnly" : false,	-- bool值，表示这个成员是不是裁判。裁判值存储配置信息。
                        "buildIndexes" : true,	-- 用来决定此成员是否构建索引，只有当次成员从来不会变成主节点的时才会设置false!!!!!!
                        "hidden" : false,	-- 用isMaster命令时查询不会出现应答消息。
                        "priority" : 1,		-- 其数值指定此节点被选举为主节点的优先级。对于可复制集，开始和故障时都会尝试选举新的主节点，它可以帮助简化选举出最强的机器成为主节点。有时候我们把这个值设置为0，让某个节点永远不会成为主节点                        
	        "tags" : {		-- 包含键值对的集合文档，通常用来区分某个数据中心的成员或服务器机房位置。标签用来指定写关注点的粒度和读设置。tags文档里，输入的值必须是字符串。

                        },
                        "slaveDelay" : NumberLong(0),	-- 从节点与主节点复制数据的延迟时间。次参数只能用在从来不会称为主节点的机器上。
                        "votes" : 1		-- 默认情况下所有的可复制集成员独有一个投票机会。可允许给某个成员投多票。
                },
                {
                        "_id" : 1,
                        "host" : "localhost:40001"
                },
                {
                        "_id" : 2,
                        "host" : "localhost:40002",
                        "arbiterOnly" : true
                }
        ],
}

        "settings" : {
                "chainingAllowed" : true,
                "heartbeatIntervalMillis" : 2000,
                "heartbeatTimeoutSecs" : 10,
                "electionTimeoutMillis" : 10000,
                "catchUpTimeoutMillis" : -1,
                "catchUpTakeoverDelayMillis" : 30000,
                "getLastErrorModes" : {		-- 为getLaseError()命令定义了额外模式的文档。这个功能依赖于可复制集的标签tags.

                },
                "getLastErrorDefaults" : {		-- 当客户端无参数调用getLastError()时使用一个指定默认参数的文档。这个选项应该仔细使用，因为它也可以在驱动里设置全局的默认getLastError()
					-- 这里表达的是写入操作在指定500ms内复制到至少2个成员上
                        "w" : 2,
                        "wtimeout" : 500
                },
                "replicaSetId" : ObjectId("607af6bc3135ca8ee34e0719")
        }
}

--可复制集状态
rs.status() -> mebres-> stateStr -- 可以查看可复制集状态
当所有的节点在位移状态1， 2， 7, 并且至少有一个节点是主节点时，可以认为可复制稳定并且在线。
状态 	状态字符串 	备注
0 	STARTUP		表示可复制集正在通过ping与其他节点成员写书并共享配置数据
1	PRIMARY 		这是主节点。可复制集永远只有一个主节点
2	SECONDARY	这是个从节点，为只读节点，这个节点如果它的优先级大于0，并且没有被标记为隐藏(hidden)模式，则可能在故障时候变成主节点。
3	RECOVERING	此节点现在无法读/写。通常在故障转移或者添加新节点后看到此状态，当恢复时，数据文件正在同步；可以通过同步查看节点的日志文件来验证它。
4	FATAL		网络仍然在连接，但是节点对ping没有响应。通常这表示该节点出现了致命错误。
5	STARTUP2		同步的初始状态
6 	UNKNOWN	还没有建立网络连接
7	ARBITER		此节点是裁判
8	DOWN		节点可以访问，而且某些点上是稳定的，但是当前不相应心跳ping消息
9	ROLLBACK	正在回滚
10	REMOVED	该节点曾经是可复制集的成员，但是现在已经删除了

恢复时在故障后恢复可复制集到最初状态的过程
总体上有2个失败类型要处理
1. 干净失败。此时该节点的数据文件仍然是完整的。
2. 绝对失败。此时节点的数据文件要么丢失，要么冲突。

--驱动与复制
如果使用MongoDB的复制机制，就需要知道几个应用相关的主题。
1. 首先就是连接与故障转移。	对于驱动来说，最重要的是isMaster自动被设置为true，表示该节点是独立的节点，或者是主从复制或可复制集中的主节点。
！要记住重要的一点，虽然可复制集的故障转移是自动的，但驱动不会隐藏故障发生的事实.处理过程如下：主节点故障或者选举新的主节点。后续的请求会发现socket连接已经破坏了，驱动会抛出一个连接异常并关闭任意数据库的socket连接。接下来是应用程序开发者决定接下来的处理工作了，这个决定依赖于执行的操作和应用的特定需求。
2，然后就是写关注点， 它允许我们决定在应用继续之前什么程度下的写数据应该被复制。
   写关注点通过允许开发者在收到答复之前指定写请求应该被复制的程度，并且允许应用程序继续执行。从技术上讲，它通过getLasetError命令上的两个参数控制写关注点: w和wtimeout, w:表示最新的写请求应该被复制到的服务器数量; wtimeout表示如果写请求无法复制到其他节点的超时毫秒数，超时此时间就会返回错误。
记住！使用w值大于1的写关注点会带来额外的延迟。可配置的谢关注点本质上允许的我们在速度和持久性之间做出平衡。如果再启用日志，则W的值为1时基本满足绝大多数应用的需求。换句话说，对于日志和分析，应该一起禁用日志和写关注点，职以来复制来提供持久性。
3. 接下来的主题是读伸缩，允许应用在复制集群里多台机器分散读请求压力。
对于读伸缩来说，复制数据库时很好的解决方案。如果单个服务器无法处理应用的读压力，就可以吧查询请求路由到可复制集中的多台服务器中。记住！主节点读取偏好是唯一一个可以确保读一直的模式。写请求首先在主节点完成。因为更新从服务器有些延迟，所以可能在从节点无法找到刚刚在主节点写入的文档数据。