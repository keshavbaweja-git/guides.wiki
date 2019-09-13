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
|Connect to a cluster node|`redis-cli -c -h <ip-cluster-node> -p <port-cluster-node>`|
|Check cluster health|`redis-cli --cluster check <ip-cluster-node>:<port-cluster-node>`|
