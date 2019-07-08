- **Replication** - Keeping a copy of the same data on multiple machines that are connected by a network.
- **Why Replicate**
  - Reduce Latency, by keeping data geographically close to users
  - Increase Availability, by having copies on data on multiple machines
  - Increase Read Throughput, by scaling out the number of machines that can serve read queries
- Data changes bring complexity to replication solution, if data never changed there would not be need to further synchronize data across machines.
- For this discussion, assume that the database is small enough to fit in one node.
- **Replica** - each node that stores a copy of the database
- Every write to the database needs to be processed by every replica

### Leader based replication (also known as active/passive or master/slave replication)
- One replica is designated as Leader, clients issue all write requests against Leader
- Other replicas are designated as Followers
- Whenever Leader writes data to it's local storage, it also sends the data change to all its followers as part of a replication log or change stream.
- Each Follower takes the log from Leader and updates its local copy of database accordingly
- For reads, clients can issue requests to Leader or any of the followers
Examples (PostgresSQL, MySQL, Oracle DataGuard, MongoDB, Kafka, RabbitMQ)

Leader based replication can be synchronous or asynchronous
### Synchronous Replication
Leader waits for all Followers to confirm that the write has been processed by them before reporting success to client.
### Asynchronous Replication
Leader does not wait for Followers confirmation that the write has been processed for reporting success to client.

It is impractical for all Followers to be set up with Synchronous Replication. Often Leader based replication is configured to be completely asynchronous. In this scenario, it is possible to run into data losses when the Leader fails, with recent writes on Leader not having been propagated to Followers.

### Implementation approaches for Leader Based Replication
#### Statement Based Replication
The leader logs every write request (statement) that it executes and sends that statement log to followers. For a relational database it means every INSERT, UPDATE and DELETE statement is forwarded to the followers. There are several issues with this approach - 
- Non-deterministic functions in statements such as NOW() will result in different data on Followers
- If statements use an auto incrementing column or rely on existing data in database, they must be executed in exact same order on all replicas.
- Statements that have side effects (triggers, stored procedure, UDFs) may result in incorrect or duplication of actions. 

#### Write Ahead Log (WAL) Shipping
A log is an append only sequence of bytes containing all writes to the database.  A log can be used to build a replica on another node. With this method, the Leader besides writing the log to disk, also ships it across to followers. This replication method is used by Postgres SQL and Oracle. 
Main disadvantage of this method is that WAL describes data at a very low level - data bytes that were changed in disk blocks. This makes replication tightly coupled with storage engine. If the database engine changes it's storage format from one version to another, it is typically not possible to run different versions of database software on Leader and Followers.

#### Logical (row-based) log replication
A logical log for a relational database is usually a  sequence of records describing writes to a database table at the granularity of a row. Logical log is decoupled from storage engine internals.

#### Trigger based replication
Statement, WAL and Logical log replication are all implemented by database system. In some replication scenarios, there might be need for additional flexibility, like controlling the data subset that gets replicated. Triggers and Stored procedures offer this flexibility, allowing application to control the replication parameters. Trigger based replication has greater overhead than other three replication methods.

### Problems with Replication Lag
It is impractical to set up a fully synchronous cluster based on Leader-based replication. Greater is the number of follower nodes in a cluster, greater are the chances that one of the follower node will be down or unreachable by network. Thus in real world most replication set ups are asynchronous. 
Asynchronous replication presents the problem of a client reading stale data from one of the follower nodes dues to replication lag.
Distributed data systems offers "eventual consistency" which implies that the data at follower replicas will be consistent after "some" time. 
#### 1. Reading your own writes
If the write to the Leader has not yet been replicated to a follower node, a client when reading from that follower will see his write as lost. The distributed data system needs to provide read-after-write consistency, also known as read-your-own-write consistency.
#### 2. Monotonic Reads
When reading from an asynchronous follower, it is possible for the client to see things moving back in time. This can happen client, for two successive read operations, reads from two different followers replicas with different replication lags. If the first read is from the follower with smaller replication lag and the second one is from the follower with greater replication lag, client will see things moving backwards in time.
Monotonic Reads is the guarantee that such kind of anomaly does not happen.
One way to achieving monotonic reads is to ensure that each client makes its read requests against the same replica.
 