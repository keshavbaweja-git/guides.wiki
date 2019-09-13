### Set up a redis server and redis-cli container
```
sudo docker network create redis
sudo docker run --name redis-1 --network redis -p 6379:6379 -d redis
sudo docker run -it --network redis --rm redis redis-cli -h redis-1
```
|Description|Command|
|-----------|-------|
|List all keys|`keys *`|
|List cluster nodes|`redis-cli -h <ip-cluster-node> -p <port-cluster-node> cluster nodes`|
|Check cluster health|`redis-cli --cluster check <ip-cluster-node>:<port-cluster-node>`|
|Connect to a cluster node|`redis-cli -c -h <ip-cluster-node> -p <port-cluster-node>`|
|Cluster information|`cluster info`|
|Cluster nodes|`cluster nodes`|
|Cluster replicas|`cluster replicas`|
|Cluster slot distribution|`cluster slots`|
|Hash slot for a key|`cluster keyslot <key>`|

