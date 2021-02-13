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