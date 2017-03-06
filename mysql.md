## 基本操作  
### MySQL连接  
```
mysql -h 192.168.1.230 -u root -p  cabbage
```  
-h表示客户端所要登录的MySQL主机名（登陆当前机器该参数可以省略），-u表示数据库用户名，-p为登录密码。

> 我的MySQL：mysql -u root -p 12345678

### 基本命令      
1. 创建数据库：create database <数据库名>;    
2. 显示数据库：show databases;
3. 删除数据库：drop database <数据库名>;    
4. 使用数据库：use <数据库名>;
5. 创建表：create table <表名> (<字段名1> <类型1> [,..., <字段名n> <类型n>]);
6. 描述表：desc <表名>;
7. 删除表：drop table <表名>;
8. 重命名表名：rename table <原表名> to <新表名>;
9. 添加数据：insert into <表名> (<字段名1>, ... , <字段名n>) values ('值1', ... , '值n');
10. 查询数据：select <字段1, ... , 字段n> from <表名> where <表达式>;  (查询数据表中所有的数据：select * from tablename;)
11. 删除数据：delete from <表名> where <表达式>;
12. 更新数据：update <表名> set <字段=新值>, ... , where <条件>;
13. 增加字段：alter table <表名> add <字段> <类型> <其他>;
14. 修改字段类型：alter table <表名> modify column <字段> <新类型(长度)>;
15. 删除字段：alter table <表名> drop <字段>;

> 1～4是对数据库的操作，5～8是对数据表的操作，9~12是对数据表的数据操作，13~15是对数据表的字段操作。  

## mysql导入导出sql文件
### 导出数据库
导出数据库用mysqldump命令（注意mysql的安装路径，即此命令的路径）：  
1. 导出数据和表结构：  
    mysqldump -u用户名 -p密码 数据库名 > 数据库名.sql  
2. 只导出表结构：  
    mysqldump -u用户名 -p密码 -d 数据库名 > 数据库名.sql

### 导入数据库
1. 首先创建空数据库：`mysql> create database abc;`
2. 导入数据库  
    * 方法一：  
        * 选择数据库：`mysql> use abc;`
        * 设置数据库编码：`mysql> set names utf8;`
        * 导入数据（注意sql文件的路径）：`mysql> source /home/abc/abc.sql;`
    * 方法二：`mysql -u用户名 -p密码 数据库名 < 数据库名.sql`

### Reference
[MySQL入门教程](http://www.cnblogs.com/mr-wid/archive/2013/05/09/3068229.html#d7)  
[mysql导入导出sql文件](http://www.cnblogs.com/yuwensong/p/3955834.html)