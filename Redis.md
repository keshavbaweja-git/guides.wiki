### Set up a redis server and redis-cli container
```
sudo docker network create redis
sudo docker run --name redis-1 --network redis -p 6379:6379 -d redis
sudo docker run -it --network redis --rm redis redis-cli -h redis-1
```
### List all keys
keys *
