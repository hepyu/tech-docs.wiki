# (1).安装

yum install -y epel-release

yum install -y supervisor

#测试是否安装成功

echo_supervisord_conf

#创建配置文件

echo_supervisord_conf > /etc/supervisord.conf

supervisor使用echo_supervisord_conf生成配置文件时报错meld3 >= 0.6.5的解决方法

#下载meld

sudo wget https://pypi.python.org/packages/45/a0/317c6422b26c12fe0161e936fc35f36552069ba8e6f7ecbd99bbffe32a5f/meld3-1.0.2.tar.gz#md5=3ccc78cd79cffd63a751ad7684c02c91

sudo tar zxvf meld3-1.0.2.tar.gz

cd meld3-1.0.2

sudo python setup.py install

sudo ldconfig

#再次执行生成配置文件成功：

sudo /usr/bin/echo_supervisord_conf

# (2). 创建配置目录以及主配置文件

为了将 Supervisor 的配置放置到独立的目录中，我们先创建目录：

cd /etc
mkdir supervisor

接着，可以继续使用echo_supervisord_conf命令，将 Supervisor 样例配置重定向输出到文件文件中：

echo_supervisord_conf > /etc/supervisor/supervisord.conf

这样，我们便生成了 Supervisor 的主配置文件supervisord.conf。

为了将 Supervisor 管理的进程配置与主配置文件区分开来，我们创建独立的目录来存放进程配置。

cd /etc/supervisor
mkdir conf.d

然后，修改主配置文件 supervisord.conf，添加以下配置，将 conf.d 目录下的进程配置引入 Supervisor 管理：

[include]
files = ./conf.d/*.ini

# (3).redis cluster配置

[program:redis-7001]
command=redis-server /etc/redis-cluster-test/redis-7001.conf
autostart=true
autorestart=true
startsecs=3

stdout_logfile=/data/coohua/logs/redis-cluster-test/redis-7001.stdout.log
stderr_logfile=/data/coohua/logs/redis-cluster-test/redis-7001.stderr.log