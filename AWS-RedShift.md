## Workload management
Allows separation of different workload types. Goal is to prioritise important workloads/queries while throttling less important workloads. Allows to 
- control number of concurrent queries
- allocate cluster resources compute and memory across workload types
- set query timeouts to abort long running queries

### Short Query Acceleration
Short queries are routed to Short query queue

### Concurrency scaling
- Spiky workloads
- Incremental automated snapshots are pushed down to S3
- Transient secondary cluster is spun up
- Detection of queuing up, spinning up transient cluster and termination of transient cluster is managed automatically by Redshift.
- For every 24hrs of primary cluster usage, 1hr of free transient secondary cluster

### Typical workload
- Continuous ingestion
- Reporting and Dashboard queries
- Heavy data processing, ELT process

### WLM Queue attributes
- % memory allocation
- Concurrency scaling mode (off/manual/auto)
- Queue priority
- User groups
- Query groups
- Query monitoring rules


### Query monitoring rule
- Detect queries with poor execution plans
- Take action - alert notification, change query priority, terminate query

Unload is better than returning all records through leader node.

## Loading Data
### Loading Data From Amazon DynamoDB table
- COPY command
- If RedShift cluster and Amazon DynamoDB table are not in the same region, specify `REGION` option on COPY command
- COPY command loads data in parallel across cluster nodes
- Data transfer incurred for COPY command counts towards table's provisioned data read throughput
- `READRATIO` option on COPY command can be used to specify read throughput percentage of DynamoDB table to be used for data transfer
- `NOLOAD` option on COPY command can be used to validate data without actually loading the data in cluster
- COPY command format
```
copy <redshift_tablename> from 'dynamodb://<dynamodb_table_name>'
authorization
readratio '<integer>';
```
- Format for `authorization`
```
IAM_ROLE 'arn:aws:iam::<aws-account-id>:role/<role-name>'
```
```
ACCESS_KEY_ID '<access-key-id>'
SECRET_ACCESS_KEY '<secret-access-key>';
```
- COPY command applies automatic compression whenever an empty table with no compression encoding is specified.