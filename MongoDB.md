### Run as Docker container
```
docker run \
--network mongo-net \
--name mongo1 \
-d \
mongo:bionic

docker run \
--network mongo-net \ 
-ti \
--rm \
mongo:bionic \
mongo --host mongo1
```

### Replication
- What - Storing multiple copies of same dataset on different machines.
- Why
  - Increase Durability
  - Increase Availability
  - Increase Read Throughput 
