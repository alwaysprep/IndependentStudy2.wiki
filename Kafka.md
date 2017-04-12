#  Machines
- SrvT2C2Master
- SrvT2C2Work01
- SrvT2C2Work02
- SrvT2C2Work03

#  Commands
cd /opt/kafka

##  in master
./bin/zookeeper-server-start.sh ./config/zookeeper.properties

### to create topic
./bin/kafka-topics.sh --create --zookeeper SrvT2C2Master:2181 --replication-factor 1 --partitions 1 --topic test
### to validate
./bin/kafka-topics.sh --list --zookeeper SrvT2C2Master:2181

## the others
./bin/kafka-server-start.sh ./config/server.properties

