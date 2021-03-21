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

注意!!!: 非常重要的是$match要在$group面前，我们不能搞反了顺序，把$match放到$group后面。返回的结果是一样的。但是这样做会让MongoDB计算所有商品的评价数量，然后抛弃所有的，只保留一个结果。通过$match前置，就可以大大减少$group操作符要处理的文档数量。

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