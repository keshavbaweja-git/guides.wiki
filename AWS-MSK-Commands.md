## 1. Check AWS CLI version
```
aws --version
```

## 2. Uninstall AWS CLI v1
```
sudo pip uninstall awscli
```

## 3. Install AWS CLI v2
```
cd /tmp
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
export PATH=$PATH:/usr/local/aws-cli/v2/current/bin
```

## Install jq
```
cd /tmp
wget https://github.com/stedolan/jq/releases/download/jq-1.6/jq-linux64
chmod +x jq-linux64
mkdir /home/ec2-user/bin
mv jq-linux64 /home/ec2-user/bin/jq
```

## 4. Export Amazon MSK Cluster ARN
```
# List Cluster ARN and name
aws kafka list-clusters | jq "[.ClusterInfoList[] | {ClusterArn, ClusterName}]"

# Export Cluster ARN
export CLUSTER_ARN=$(aws kafka list-clusters | jq -r '.ClusterInfoList[] | select(.ClusterName == "MSKWorkshopCluster") | .ClusterArn')
```

## 5. View Amazon MSK Cluster Information
```
aws kafka describe-cluster --cluster-arn $CLUSTER_ARN | jq "."
```

## 6. Export Kafka brokers
```
export MY_BROKERS=$(aws kafka  get-bootstrap-brokers --cluster-arn $CLUSTER_ARN | jq -r ".BootstrapBrokerString")

export MY_BROKERS_TLS=$(aws kafka  get-bootstrap-brokers --cluster-arn $CLUSTER_ARN | jq -r ".BootstrapBrokerStringTls")
```

## 7. Export Zookeeper servers
```
export MY_ZK=$(aws kafka describe-cluster --cluster-arn $CLUSTER_ARN | jq -r ".ClusterInfo.ZookeeperConnectString")
```

## 8. Add Kafka binaries to PATH
```
export PATH=$PATH:/home/ec2-user/kafka/bin
```

## 9. Create topic
```
kafka-topics.sh \
--zookeeper $MY_ZK \
--create \
--topic ExampleTopic10 \
--partitions 10 \
--replication-factor 3

kafka-topics.sh \
--zookeeper $MY_ZK \
--create \
--topic TestAclFail \
--partitions 10 \
--replication-factor 3
```

## 10. Describe topic
```
kafka-topics.sh --zookeeper $MY_ZK --describe
kafka-topics.sh --zookeeper $MY_ZK --describe --topic ExampleTopic10
```

## 11. Start Kafka console producer
```
kafka-console-producer.sh --broker-list $MY_BROKERS --topic ExampleTopic10
```

## 12. Start Kafka console consumer
```
kafka-console-consumer.sh --bootstrap-server $MY_BROKERS --topic ExampleTopic10 --from-beginning
```

## 13. Delete topic
```
kafka-topics.sh --zookeeper $MY_ZK --delete --topic ExampleTopic10
```

## 14. Partition Reassignment
``` 
# Create a file topics-to-move.json with following contents
# { "topics": [ { "topic" : "ExampleTopic10"}], "version":1}

kafka-reassign-partitions.sh --zookeeper $MY_ZK \
--topics-to-move-json-file topics-to-move.json \
--broker-list "1,2,3,4,5,6" --generate

# Create a file expand-cluster-reassignment.json with contents of proposed partition reassignment configuration

kafka-reassign-partitions.sh --zookeeper $MY_ZK \
--reassignment-json-file expand-cluster-reassignment.json \
--execute

kafka-reassign-partitions.sh --zookeeper $MY_ZK \
--reassignment-json-file expand-cluster-reassignment.json \
--verify
```

## 15. Run Prometheus in a Docker container
```
sudo docker run -d -p 9090:9090 \
--name=prometheus \
-v /home/ec2-user/environment/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml \
-v /home/ec2-user/environment/prometheus/targets.json:/etc/prometheus/targets.json prom/prometheus \
--config.file=/etc/prometheus/prometheus.yml
```

## 16. Run Grafana in a Docker container
```
docker run -d -p 3000:3000 \
--name=grafana -e "GF_INSTALL_PLUGINS=grafana-clock-panel" \
grafana/grafana
```

## Setup topic authorization
```
kafka-acls.sh \
--authorizer-properties \
zookeeper.connect=$MY_ZK \
--add \
--allow-principal $dn \
--operation Read \
--group=* \
--topic ExampleTopic10

kafka-acls.sh \
--authorizer-properties \
zookeeper.connect=$MY_ZK \
--add \
--allow-principal $dn \
--operation Write \
--topic ExampleTopic10

kafka-acls.sh \
--authorizer-properties \
zookeeper.connect=$MY_ZK \
--list \

```


## Start Kafka console consumer with TLS
```
kafka-console-consumer.sh \
--bootstrap-server $MY_BROKERS_TLS \
--topic ExampleTest10 \
--consumer.config /tmp/client.properties_tls \
--from-beginning
```