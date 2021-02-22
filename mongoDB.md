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
