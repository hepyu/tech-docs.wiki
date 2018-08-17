yum -y install epel-release

更新完成之后，就可安装pip：

yum -y install python-pip

安装完成之后清除cache：

yum clean all
 
如果pip install 出现问题可以试试命令

pip install setuptools==33.1.1