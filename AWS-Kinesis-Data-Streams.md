### Overview
- Ingest, durably store and process large amounts of streaming data in real time
- Kinesis streaming data platform
  - Kinesis Video Streams
  - Kinesis Data Streams
  - Kinesis Data Firehose (Publishes records from a data stream into S3, Redshift, Elasticsearch or Splunk)
  - Kinesis Data Analytics
- Use cases
  - Accelerated log and data feed intake and processing
  - Real-time metrics and reporting
  - Real-time data analytics
  - Complex stream processing

### Terms
#### Data Record
Unit of data stored by Kinesis Data Streams. Each data record has a sequence number that is unique per partition-key within its shard.
#### Data Stream
A collection of data records
#### Shard
- A shard stores a subset of collection of data records in a data steam. 
- Total capacity and throughput of a data stream is proportional to the number of shards.
- Number of shards associated with a data stream can be increased or decreased 
- Unit of charging model for data streams
#### Producer
A producer publishes a data record to data stream for ingestion. A producer must specify - data stream name, partition key, data blob. A partition key determines the shard in the stream to which the data record is added to.
#### Consumer
#### Partition Key
A partition key is a Unicode string with a maximum length of 256 bytes. An MD5 hash function is used to map partition key to 128-bit integer values and to map associated data records to shards. 

### Quotas
[Quotas](https://github.com/awsdocs/amazon-kinesis-data-streams-developer-guide/blob/master/doc_source/service-sizes-and-limits.md)