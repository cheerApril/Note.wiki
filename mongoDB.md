官方的安装的教程文档:https://docs.mongodb.com/manual/tutorial/install-mongodb-on-red-hat/
安装完之后要启动一下mongoDB的服务：
1. You can start the mongod process by issuing the following command:\n
sudo systemctl start mongod \n
2.As needed, you can stop the mongod process by issuing the following command:\n
sudo systemctl stop mongod \n
3.You can restart the mongod process by issuing the following command:\n
sudo systemctl restart mongod\n
4.Start a mongo shell on the same host machine as the mongod. You can run the mongo shell without any command-line options to connect to a mongod that is running on your localhost with default port 27017\n
mongo\n


MongoDB only supports the 64-bit versions of these platforms.
// 关闭自动更新，但是我是自己模拟器玩的就无所谓了
You can specify any available version of MongoDB. However yum upgrades the packages when a newer version becomes available. To prevent unintended upgrades, pin the package. To pin a package, add the following exclude directive to your /etc/yum.conf file:
exclude=mongodb-org,mongodb-org-server,mongodb-org-shell,mongodb-org-mongos,mongodb-org-tools

