## SQL基本知识
* 基本命令
1. 启动MySQL数据库   net start mysql
2. 关闭MySQL数据库   net stop mysql
* 客户端登录MySQL
1. 登录  mysql -u root -p 123 -h localhost<br>
  其中 -u 后面是用户名； -p后面是密码； -h后面是主机名；
2. 退出 quit或exit
## SQL语句
### DDL语句<br>
  `DDL语句是用来定义数据库对象：库、表、列等`<br>
  * 查看数据库名称  `SHOW DATABASES`;
  * 切换数据库    `USE mydb1`;
  * 创建数据库   `CREATE DATABASE [IF NOT EXITS] mydb1`;
  * 删除数据库   `DROP DATABASE [IF EXITS] mydb1`;
  * 修改数据库编码  `ALTER DATABASE mydb1 CHARACTER SET utf-8`;
  * 数据类型<br>
      * double 浮点型
      * decimal 浮点型
      * int 整形
      * char 固定长度的字符串类型
      * varchar 可变长度的字符串类型
      * blob 字节类型
      * date 日期类型，格式为yyyy-MM-dd
      * timestamp 时间戳类型
  * 操作表结构
      * 创建表   CREATE TABLE 表名{ 列名  列类型, 列名  列类型};
      * 修改表结构  
         1. 修改stu表添加classname列  ALTER TABLE stu `ADD` (classname varchar(100));
         2. 修改stu表的gender列类型为char(2)  ALTER TABLE stu `MODIFY` gender sex CHAR(2);
         3. 修改stu表的列名称gender为sex  ALTER TABLE stu `CHANGE` gender sex CHAR(2);
         4. 删除stu表的classname列   ALTER TABLE stu `DROP` classname;
***
### DML语句
* 插入数据
  * 语法： INSERT INTO 表名(列名1，列名2, ...) VALUES(值1，值2,...);
* 修改数据
  * 语法： UPDATE 表名 SET 列名1=值1，....,列名n=值n [WHERE 条件];
* 删除数据
  * 语法:  DELETE FROM 表名 [WHERE 条件];
  * 语法： TRUNCATE TABLE 表名
  * DELETE和TRUNCATE区别：DELETE效率没有TRUNCATE高，因为TRUNCATE先删除table，再CREATE table;
  * TRUNCATE删除记录无法回滚，但是DELETE删除记录可以回滚;
***
### DCL语句
* 创建用户：CREATE USER 用户名@地址 IDENTIFIED BY '密码';
    1. CREATE

***
### DQL语句


***