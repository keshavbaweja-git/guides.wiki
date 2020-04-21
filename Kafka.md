## Introduction
Kafka is a<br> 
* **distributed**<br>
* **scalable**<br>
* **replicated**<br>
* **partitioned**<br>
* **fault tolerant**<br>
* **stream processing platform**.

## Key Concepts  
* Kafka runs on a distributed cluster of servers.
* Records are published to and stored in distributed topics.
* Each record consists of a Key, Value and Timestamp.

## Topics and Logs
* Topic is a category to structure message publication  
* Topic is always multi subscriber  
* Topic is implemented as partitioned, ordered, immutable append only commit log.
* Topic partitions allow a topic to expand beyond storage capacity available on one node.
* Each record in a partition is assigned a sequential id number called the offset.
* All published records are durably persisted for a configurable retention period.
* Only metadata retained on a per-consumer basis is the offset of the consumer in the partition log.
* Each partition has one server that acts as "leader" and zero or more servers that act as "followers".
* The leader handles all read-write requests for the partition while the followers passively replicate the leader.
