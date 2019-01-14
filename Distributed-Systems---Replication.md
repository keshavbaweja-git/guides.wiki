- **Replication** - Keeping a copy of the same data on multiple machines that are connected by a network.
- **Why Replicate**
  - Reduce Latency, by keeping data geographically close to users
  - Increase Availability, by having copies on data on multiple machines
  - Increase Read Throughput, by scaling out the number of machines that can server read queries
- Data changes bring complexity to replication solution, if data never changed there would not be need to further synchronize data across machines.
- For this discussion, assume that the database is small enough to fit in one node.
- **Replica **- each node that stores a copy of the database
- Every write to the database needs to be processed by every replica

### Leader based replication (also known as active/passive or master/slave replication)
- One replica is designated as Leader, clients issue all write requests against Leader
- Other replicas are designated as Followers
- Whenever Leader writes data to it's local storage, it also sends the data change to all its followers as part of a replicatoin log or change stream.
- Each Follower takes the log from Leader and updates its local copy of database accordingly
- For reads, clients can issue requests to Leader or any of the followers
Examples (PostgresSQL, MySQL, Oracle DataGuard, MongoDB, Kafka, RabbitMQ

Leader based replication can be synchronous or asynchronous
### Synchronous Replication
Leader waits for all Followers to confirm that the write has been processed by them before reporting success to client.
### Asynchronous Replication
Leader does not wait for Followers confirmation that the write has been processed for reporting success to client.

It is impractical for all Followers to be set up with Synchronous Replication. Often Leader based replication is configured to be completely asynchronous. In this scenario, it is possible to run into data losses when the Leader fails, with recent writes on Leader not having been propagated to Followers.

 
