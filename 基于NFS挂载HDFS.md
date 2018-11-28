# 背景

需要hadoop 2.X以上版本，hadoop自带插件支持。

NFS可以与DataNode，NameNode或任何HDFS客户端位于同一主机上。

[官网教程](https://hadoop.apache.org/docs/r2.8.0/hadoop-project-dist/hadoop-hdfs/HdfsNfsGateway.html)

# 服务端配置

打开 core-site.xml 增加配置：

    <property>
        # 允许用户
        <name>hadoop.proxyuser.root.groups</name>
        <value>*</value>
    </property>
    <property>
        <name>hadoop.proxyuser.root.hosts</name>
        <value>*</value>
    </property>

