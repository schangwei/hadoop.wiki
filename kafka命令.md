
## 创建topic（60个分区，2个副本）
bin/kafka-topics.sh --create --zookeeper 01.zookeeper.antiycloud.com --replication-factor 2 --partitions 60 --topic test

## 列出topic
./bin/kafka-topics.sh --list --zookeeper 01.zookeeper.antiycloud.com

## 消费
./bin/kafka-console-consumer.sh --bootstrap-server 01.kafka.antiycloud.com:9092 --topic test --from-beginning

## 生产
./bin/kafka-console-producer.sh --broker-list 01.kafka.antiycloud.com:9092 --topic test


## 描述topic
./bin/kafka-topics.sh --describe --zookeeper 01.zookeeper.antiycloud.com

## 删除topic
./bin/kafka-topics.sh --delete --topic test --zookeeper 01.zookeeper.antiycloud.com

## 获取消费者Group列表
./bin/kafka-consumer-groups.sh --list --bootstrap-server 01.kafka.antiycloud.com:9092

## 获取消费者Group 详细信息
bin/kafka-consumer-groups.sh --bootstrap-server 02.kafka.antiycloud.com:9092 --describe --group tidtest1

## 删除消费者Group
./bin/kafka-consumer-groups.sh --delete --bootstrap-server 01.kafka.antiycloud.com:9092 --group tidtest2

## 重置offset
bin/kafka-consumer-groups.sh --bootstrap-server a02.kafka.antiycloud.com:9092 --group group_test --topic scw_test_topic --execute --reset-offsets --to-offset 1

## 增加副本
* bin/kafka-reassign-partitions.sh --zookeeper a01.zookeeper.antiycloud.com,a02.zookeeper.antiycloud.com,a03.zookeeper.antiycloud.com --reassignment-json-file /dev/shm/a.json --execute

* bin/kafka-reassign-partitions.sh --zookeeper a01.zookeeper.antiycloud.com,a02.zookeeper.antiycloud.com,a03.zookeeper.antiycloud.com --reassignment-json-file /dev/shm/a.json --verify

<code>
{
  "version": 1,
  "partitions": [
    {
      "topic": "test",
      "partition": 0,
      "replicas": [
        2,
        0,
        1
      ]
    },
    {
      "topic": "test",
      "partition": 1,
      "replicas": [
        0,
        1,
        2
      ]
    },
    {
      "topic": "test",
      "partition": 2,
      "replicas": [
        1,
        2,
        0
      ]
    }
  ]
}
</code>
