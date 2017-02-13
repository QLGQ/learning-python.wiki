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

### Reference
[MySQL入门教程](http://www.cnblogs.com/mr-wid/archive/2013/05/09/3068229.html#d7)