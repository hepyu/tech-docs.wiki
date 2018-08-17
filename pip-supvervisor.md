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