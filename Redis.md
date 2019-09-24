### Set up a redis server and redis-cli container
```
docker network create redis-net
docker run -d --name redis-server-1 --network redis-net -p 6379:6379 --mount source=redis-data,target=/data \
redis redis-server --appendonly yes
docker run -it --name redis-client-1 --network redis-net redis redis-cli -h redis-server-1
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
