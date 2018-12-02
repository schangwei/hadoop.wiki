# 背景

需要hadoop 2.X以上版本，hadoop自带插件支持。

NFS可以与DataNode，NameNode或任何HDFS客户端位于同一主机上。

[官网教程](https://hadoop.apache.org/docs/r2.8.0/hadoop-project-dist/hadoop-hdfs/HdfsNfsGateway.html)

# 服务端配置

打开 core-site.xml 增加配置，假设代理用户为**root**：

    <property>
        <name>hadoop.proxyuser.root.groups</name>
        <value>*</value>
    </property>
    <property>
        <name>hadoop.proxyuser.root.hosts</name>
        <value>*</value>
    </property>

开启portmap服务，需要root权限: 

    开启服务:
    hadoop/sbin/hadoop-daemon.sh --script /home/antiy/hadoop/bin/hdfs start portmap
    关闭服务:
    hadoop/sbin/hadoop-daemon.sh --script /home/antiy/hadoop/bin/hdfs stop portmap

开启nfs3服务，需要普通权限：

    开启服务：
    hadoop/sbin/hadoop-daemon.sh --script /home/antiy/hadoop/bin/hdfs start nfs3
    关闭服务：
    hadoop/sbin/hadoop-daemon.sh --script /home/antiy/hadoop/bin/hdfs stop nfs3

# 客户端配置

## 验证

    rpcinfo  -p  $nfs_server_ip 

## mount 挂载

    mkdir /data
    mount -t nfs -o vers=3,proto=tcp,nolock,noacl,sync $nfs_server_ip:/  /data
    