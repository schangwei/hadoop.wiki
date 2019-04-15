    # 启动gremlin命令行
    ./bin/gremlin.sh

    # 连接服务
    graph = JanusGraphFactory.open('./socket-http-janusgraph-hbase-es.properties')

    # 回滚事务
    graph.tx().rollback()

    # 回滚全部事务
    for(i=0;i<size;i++) {graph.getOpenTransactions().getAt(0).rollback()} //size替换为事务的数量

    # 获取g
    g = graph.traversal()

    # 查询事务
    graph.getOpenTransactions()
    
    # INSTALLED -> REGISTERED
    mgmt = graph.openManagement();mgmt.updateIndex(mgmt.getGraphIndex('byVertexIDUnique'), SchemaAction.REGISTER_INDEX).get();mgmt.commit()

