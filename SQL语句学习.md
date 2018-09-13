## SQL基本知识
* 基本命令
1. 启动MySQL数据库   net start mysql
2. 关闭MySQL数据库   net stop mysql
* 客户端登录MySQL
1. 登录  mysql -u root -p 123 -h localhost<br>
  其中 -u 后面是用户名； -p后面是密码； -h后面是主机名；
2. 退出 quit或exit
## SQL语句
* DDL语句<br>
  `DDL语句是用来定义数据库对象：库、表、列等`<br>
  * 查看数据库名称  `SHOW DATABASES`;
  * 切换数据库    `USE mydb1`;
  * 创建数据库   `CREATE DATABASE [IF NOT EXITS] mydb1`;
  * 删除数据库   `DROP DATABASE [IF EXITS] mydb1`;
  * 修改数据库编码  `ALTER DATABASE mydb1 CHARACTER SET utf-8`;
  * 数据类型<br>
   　 * int 整形
      * double 浮点型
      * decimal 浮点型

***
* DML语句

* DCL语句

* DQL语句