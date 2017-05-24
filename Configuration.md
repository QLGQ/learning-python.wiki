## service 
根据服务安装的方式的不同，可以选择不同的启动服务的方式。

## 根据配置文件重启
如果不是源码下载的，则其配置文件可能写在`/etc/init.d/`中，这时有两种方法启动服务：  
* 配置文件：`sudo /etc/init.d/supervisor restart`。  
* service命令：`sudo service supervisor restart`。

> 这两种启动方式是等价的，如果重启服务失败，则说明配置文件中的脚本可能存在问题，得使用其他方式重启服务。

## 不同服务独有的启动方式
supervisor的重启方式：`sudo supervisorctl`（首先进入supervisor界面），`restart enoc-uwsgi`（执行重启任务）。  
执行命令`sudo supervisorctl status`可以看到supervisor监控的服务的运行状态。

> 注意以上两种重启服务的区别：第一种会重启supervisor监控的所有服务，第二种可以有选择的重启某项服务，显得更优雅。