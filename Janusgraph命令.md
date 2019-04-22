    # 启动gremlin命令行
    ./bin/gremlin.sh

    # 连接服务
    graph = JanusGraphFactory.open('./socket-http-janusgraph-hbase-es.properties')

    # 回滚事务
    graph.tx().rollback()

    # 回滚全部事务
    for(i=0;i<size;i++) {graph.getOpenTransactions().getAt(0).rollback()} //size替换为事务的数量
    for(tx in graph.getOpenTransactions()) tx.rollback()

    # 获取g
    g = graph.traversal()

    # 查询事务
    graph.getOpenTransactions()
    
    # INSTALLED -> REGISTERED
    mgmt = graph.openManagement();
    mgmt.updateIndex(mgmt.getGraphIndex('byVertexIDUnique'), SchemaAction.REGISTER_INDEX).get();
    mgmt.commit();
    
    # REINDEX
    mgmt = graph.openManagement();
    mgmt.updateIndex(mgmt.getGraphIndex("byVertexIDUnique"), SchemaAction.REINDEX).get();
    mgmt.commit();

    # 查询索引状态
    mgmt = graph.openManagement();
    index = mgmt.getGraphIndex('byVertexIdUnique');
    index.getIndexStatus(mgmt.getPropertyKey('id'));
    mgmt.commit();

    # 等待索引 REGISTERED状态完成
    ManagementSystem.awaitGraphIndexStatus(graph, 'byVertexIDUnique').status(SchemaStatus.REGISTERED).call()
    
    # 等待索引 ENABLED状态完成
    ManagementSystem.awaitGraphIndexStatus(graph, "byVertexIDUnique").status(SchemaStatus.ENABLED).call()

    # 获取所有节点标签
    mgmt = graph.openManagement();
    mgmt.getVertexLabels();
    mgmt.commit();

    # 获取所有边标签
    mgmt = graph.openManagement();
    mgmt.getRelationTypes(EdgeLabel.class)
    mgmt.commit();

    # 获取所有节索引
    mgmt = graph.openManagement();
    mgmt.getGraphIndexes(Vertex.class);
    mgmt.commit();
    
    # 创建索引
    graph.tx().rollback();
    mgmt = graph.openManagement();
    mgmt.buildIndex('byVertexTags', Vertex.class).addKey(mgmt.getPropertyKey('tags')).buildCompositeIndex();
    mgmt.commit();

    # 加载scheam
    :load ../tid-janusgraph-schema.groovy
    defineTidSchema(graph)


