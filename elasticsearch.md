# (1).elasticsearch5.6.8安装

从官网下载执行  rpm -ivh x.tar.gz

systemctl start|stop|status elasticsearch

如果启动失败，进入/usr/share/elasticsearch/bin目录启动./elasticsearch

如果报错，按照提示解决。

典型错误：

提示config没有，建立/usr/share/elasticsearch/config,然后将/etc/elasticsearch/*的文件都copy到这里。

内存不够，修改config/jvm.option里的xmn,xmx。

不允许root启动，suadd es -p 123456，然后su es后启动。

各种权限问题。

还不行/etc/profile：export ES_JAVA_OPTS="-Xmx512m -Xms512m"
；然后source /etc/profile

还不行：~/.bashrc
；export ES_JAVA_OPTS="-Xmx512m -Xms512m"

# (2).命令

## 1.查看集群健康情况

http://ip:9200/_cluster/health

## 2.查看所有分片情况

http://ip:9200/_cat/shards


# (QA).各种问题：

## QA1.es-head出现yellow情况。

http://ip:9200/_cluster/health查看集群健康情况。

{"cluster_name":"CollectorDBCluster","status":"yellow","timed_out":false,"number_of_nodes":1,"number_of_data_nodes":1,"active_primary_shards":37,"active_shards":37,"relocating_shards":0,"initializing_shards":0,**"unassigned_shards":5**,"delayed_unassigned_shards":0,"number_of_pending_tasks":0,"number_of_in_flight_fetch":0,"task_max_waiting_in_queue_millis":0,"active_shards_percent_as_number":88.09523809523809}

