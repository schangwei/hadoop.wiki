ZooKeeper集群最少创建3个节点，且必须为奇数节点，建议最多不要超过7个节点，因为写入成本要高于读取成本。

参考链接：
    
    https://www.w3cschool.cn/zookeeper/zookeeper_overview.html
    http://zookeeper.apache.org/doc/current/zookeeperStarted.html

# 下载

    wget http://mirror.bit.edu.cn/apache/zookeeper/stable/zookeeper-3.4.12.tar.gz

解压到/home/antiy/zookeeper目录。

# 配置

    cp conf/zoo_sample.cfg conf/zoo.cfg
    vi conf/zoo.cfg

    tickTime = 2000
    dataDir = /home/antiy/data/storge/zookeeper
    clientPort = 2181
    initLimit = 10
    syncLimit = 5

# 启动server
    
    bin/zkServer.sh start
    
# 启动CLI

    bin/zkCli.sh

# 关闭server

    bin/zkServer.sh stop

# 复制模式

生产环境需要配置为复制模式，修改每个节点配置文件 conf/zoo.cfg

    tickTime = 2000
    dataDir = /home/antiy/data/storge/zookeeper
    clientPort = 2181
    initLimit = 10
    syncLimit = 5
    server.1=master:2888:3888
    server.2=slave1:2888:3888
    server.3=slave2:2888:3888

在dataDir目录下创建myid, 内容为server.X中的X值

    echo "X" > /home/antiy/data/storge/zookeeper/myid

分别在每个节点上创建修改这个配置文件，并启动服务。


## 相关问题

* 网卡非本机IP需要配置

    quorumListenOnAllIPs=true