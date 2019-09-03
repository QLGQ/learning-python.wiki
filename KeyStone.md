# 认证服务
## 安装和配置
### 创建数据库
```
[root@controller ~]# mysql -uroot -p123456
# 创建keystone数据库
MariaDB [(none)]> CREATE DATABASE keystone;
Query OK, 1 row affected (0.00 sec)
# 授予数据库访问权限
MariaDB [(none)]> GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'localhost' \  
 IDENTIFIED BY 'KEYSTONE_DBPASS';
Query OK, 0 rows affected (0.00 sec)
MariaDB [(none)]> GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'%' \    
 IDENTIFIED BY 'KEYSTONE_DBPASS';
Query OK, 0 rows affected (0.00 sec)
# 用合适的密码替换KEYSTONE_DBPASS。
```

### 安装软件包
[root@controller ~]# yum install openstack-keystone httpd mod_wsgi -y

### 编辑/etc/keystone/keystone.conf文件
[root@controller ~]# cd /etc/keystone/  
[root@controller keystone]# cp keystone.conf keystone.conf.bak  
[root@controller keystone]# egrep -v "^#|^$" keystone.conf.bak > keystone.conf  
[root@controller keystone]# vim keystone.conf  
添加如下内容：  
```
[database]
...
connection = mysql+pymysql://keystone:KEYSTONE_DBPASS@controller/keystone

[token]
...
provider = fernet
```
### 导入数据库
[root@controller ~]# su -s /bin/sh -c "keystone-manage db_sync" keystone

### 初始化Fernet key数据库
[root@controller ~]# keystone-manage fernet_setup --keystone-user keystone --keystone-group keystone  
[root@controller ~]# keystone-manage credential_setup --keystone-user keystone --keystone-group keystone

### 引导身份认证
[root@controller ~]# keystone-manage bootstrap --bootstrap-password admin \  
--bootstrap-admin-url http://controller:35357/v3/ \  
--bootstrap-internal-url http://controller:35357/v3/ \  
--bootstrap-public-url http://controller:5000/v3/ \  
--bootstrap-region-id RegionOne

### 配置httpd服务器
[root@controller ~]# sed -i 's/#ServerName www.example.com:80/ServerName controller/g' /etc/httpd/conf/httpd.conf   
[root@controller ~]# ln -s /usr/share/keystone/wsgi-keystone.conf /etc/httpd/conf.d/

### 启动http服务
[root@controller ~]# systemctl enable httpd.service  
[root@controller ~]# systemctl start httpd.service  
[root@controller ~]# netstat -lntp |grep http

### 配置管理用户
[root@controller ~]# export OS_USERNAME=admin  
[root@controller ~]# export OS_PASSWORD=admin  
[root@controller ~]# export OS_PROJECT_NAME=admin  
[root@controller ~]# export OS_USER_DOMAIN_NAME=Default  
[root@controller ~]# export OS_PROJECT_DOMAIN_NAME=Default  
[root@controller ~]# export OS_AUTH_URL=http://controller:35357/v3  
[root@controller ~]# export OS_IDENTITY_API_VERSION=3  

### 创建用户、域、角色
[root@controller ~]# openstack project create --domain default \
  --description "Service Project" service  
![创建Service Project](https://s1.51cto.com/wyfs02/M02/8C/B4/wKiom1h0x47Tdm9kAAAxq_oR1b4329.png-wh_500x0-wm_3-wmp_4-s_1186590532.png)  
[root@controller ~]# openstack project create --domain default  \
 --description "Demo Project" demo  
![创建Demo Project](https://s4.51cto.com/wyfs02/M00/8C/B4/wKiom1h0x6SzXW1JAAAxAmTv45I837.png-wh_500x0-wm_3-wmp_4-s_3777440243.png)  
[root@controller ~]# openstack user create --domain default  \
 --password-prompt demo
 密码123456  
![创建 demo 用户](https://s2.51cto.com/wyfs02/M02/8C/B0/wKioL1h0x72hcRHhAAAwrDTHUos535.png-wh_500x0-wm_3-wmp_4-s_3624324810.png)  
[root@controller ~]# openstack role create user  
![创建user角色](https://s4.51cto.com/wyfs02/M00/8C/B0/wKioL1h0yA2A13BUAAAYcvp_ykM009.png-wh_500x0-wm_3-wmp_4-s_2868226436.png)  
[root@controller ~]# openstack role add --project demo --user demo user  

### 验证
[root@controller ~]# unset OS_AUTH_URL OS_PASSWORD  
[root@controller ~]# openstack --os-auth-url http://controller:35357/v3  \
 --os-project-domain-name Default \
 --os-user-domain-name Default \ 
 --os-project-name admin \
 --os-username admin token issue
[root@controller ~]# 密码admin  
[root@controller ~]# openstack --os-auth-url http://controller:5000/v3 \
  --os-project-domain-name Default \
  --os-user-domain-name Default  \
  --os-project-name demo \
  --os-username demo token issue
[root@controller ~]# 密码123456  
![验证](https://s3.51cto.com/wyfs02/M01/8C/B0/wKioL1h0yFzRN8dFAADBns2H7Zw955.png-wh_500x0-wm_3-wmp_4-s_2380894222.png)

### 创建OpenStack客户端环境脚本
[root@controller ~]# vim admin-openrc  
添加如下内容  
```
export OS_PROJECT_DOMAIN_NAME=Default
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_NAME=admin
export OS_USERNAME=admin
export OS_PASSWORD=admin
export OS_AUTH_URL=http://controller:35357/v3
export OS_IDENTITY_API_VERSION=3
export OS_IMAGE_API_VERSION=2
```

[root@controller ~]# vim demo-openrc  
添加如下内容  
```
export OS_PROJECT_DOMAIN_NAME=Default
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_NAME=demo
export OS_USERNAME=demo
export OS_PASSWORD=123456
export OS_AUTH_URL=http://controller:35357/v3
export OS_IDENTITY_API_VERSION=3
export OS_IMAGE_API_VERSION=2
```

### 验证
[root@controller ~]# . admin-openrc  
[root@controller ~]# . demo-openrc   
[root@controller ~]# openstack token issue  
![请求认证令牌](http://images2017.cnblogs.com/blog/1024482/201709/1024482-20170927133630715-491329548.png)