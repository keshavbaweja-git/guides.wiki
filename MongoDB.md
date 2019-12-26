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