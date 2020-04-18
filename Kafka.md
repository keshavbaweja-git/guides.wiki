### Performance Optimization
Performance dimensions
- Throughput (messages/bytes per sec)
- Latency (end to end time: producer => broker => consumer)
- Durability
- Availability


***
### Throughput
* #### Number of partitions
Partition is the unit of parallelism in a Kafka set up. Both the producer and broker can producer to & persist messages respectively from multiple partitions in parallel. On the consumer side, each partition is processed by a single thread in a consumer group.
Higher number of partitions will provide higher throughput, however a very large number of partitions can result in longer recovery times in case of leader failures. [Guidelines](https://www.confluent.io/blog/how-choose-number-topics-partitions-kafka-cluster)
* #### Batch size `batch.size`
