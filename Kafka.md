#  Machines
- SrvT2C2Master
- SrvT2C2Work01
- SrvT2C2Work02
- SrvT2C2Work03

#  Commands
##  in master
/opt/kafka/bin/zookeeper-server-start.sh /opt/kafka/config/zookeeper.properties

### to create topic
/opt/kafka/bin/kafka-topics.sh --create --zookeeper SrvT2C2Master:2181 --replication-factor 1 --partitions 1 --topic test
### to validate
/opt/kafka/bin/kafka-topics.sh --list --zookeeper SrvT2C2Master:2181

## the others
/opt/kafka/bin/kafka-server-start.sh /opt/kafka/config/server.properties

