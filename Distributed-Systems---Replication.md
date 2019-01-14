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
