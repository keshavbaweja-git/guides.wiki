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

- Replica Set - A group of _mongod_ processes that maintain the same data set, thus offering data durability, availability through "replication"
- Replica Set constituents
  - Exactly one Primary 
  - One or more Secondary
  - One or more Arbiter
- All writes are processed by Primary
- Secondary provides a copy of the dataset by asynchronously replicating Primary's OpLog entries
- Arbiter does not hold any data itself, but offers a cheap mechanism to achieve quorum in replica set elections for Primary.

### Write Concern
- Level of acknowledgment requested from MongoDB instances for a write operation.
- Expressed as `{w: <value>, j: <boolean>, timeout: <number>}`
  - w - no. of mongod instances to which write operation has propagated
  - j - write operation has been persisted to on-disk journal
  - wtimeout - timeout specified to avoid indefinite blocking on client side

### Replica Set - Read Preference
- By default, all clients read from Primary instance.
- A read preference can be specified to alter this behaviour.
- Read Preference consists of 
  - Read Preference mode
    - `primary`
    - `primaryPreferred`
    - `nearest`
    - `secondary`
    - `secondaryPreferred`
  - Tag Set
  - Max Staleness Seconds
-  