## Glue
- Serverless, managed ETL service
- Discover data schemas using Crawlers
- Persist data schemas in Data Catalog
- ETL engine that can generate transformation code
- Built in transformations
- Job scheduler: dependency resolution, monitoring and retries
- Apache Spark jobs in Scala and Python
- Python shell scripts
- Interactive analysis using Jupyter/JupyterLabs notebooks
- Build ETL jobs using a visual editor
- Data analysts and scientists can use Glue DataBrew to visually clean, enrich and normalize data without writing code
- With Glue Elastic Views, use SQL to combine and replicate data across different data stores

## Data sources
- Relational data stores
- S3
- Streaming data sources: Kinesis, MSK, Kafka

## Targets
- Relational data stores
- S3
- OpenSearch
- Streaming targets: Kinesis, MSK, Kafka

## Data catalog
- Schema: table definitions, column types
- Physical location of data
- Compatible with Hive meta-store
- Integrated with Athena, Redshift Spectrum and EMR

## Crawler
- A crawler connects to a data store, progresses through a prioritized list of classifiers to determine the schema for your data, and then creates metadata tables in your data catalog.
- Scheduled and On-demand execution

## Schema Registry
- Validate and control evolution of streaming data using schemas in Avro and JSON Schema formats
- Apache licensed serializer and deserializer
- Integrate with Java applications - Apache Kafka, MSK, Kinesis Data Streams, Apache Flink, Kinesis Data Analytics
- Safe schema evolution
- Save costs: Serializers convert data into a binary format which can be compressed, reducing data transfer and storage costs
- Performance efficiency: Identify eligible data records based on schema, without having to parse entire content

### ETL job triggers
- On demand
- Scheduled
- Job completion
Manage dependencies between ETL jobs using job completion triggers

## ETL job error handling
- Glue retries a job three time in failure scenarios
- Errors and metrics are published to CloudWatch
- CloudWatch event rules can be defined with source as Glue events and target and Lambda function for remediation

## Integration - Redshift
- For data movement against Redshift, AWS Glue issues COPY and UNLOAD commands to achieve maximum throughput
- For this, a S3 bucket is used as a Staging directory
- Glue passes in temporary credentials for accessing S3 to IAM role for Glue job, these temporary credentials expire after an hour
- To address this, you can associated one or more IAM roles with Amazon Redshift itself and reference this role in Glue job
- By default, data is staging directory in S3 when reading from S3 is encrypted with SSE-S3. You can specify a KMS key for SSE-KMS


## Job sizing
- 1 DPU: 4 vCPU + 16 GB RAM
- 1 DPU: 2 executors (Standard Worker)
- 1 DPU: 1 executor (G.1X, G.2X)
- 1 DPU: 8 tasks

### For formats like gzip that can't be split
- No. of input partitions = no. of files

### For formats that can be split
- Input split size for semi-structured formats like csv, json : 64 MB
- Input split size for structured formats like parquet, orc: 128 MB
- No. of input partitions = (Total file size) / Input split size

### After no. of partitions are known
- No. of tasks = No. of input partitions
- No. of executors = (No. of tasks) / 4
- No. of DPUs = (No. of executors + 1(driver)) / 2  

### Max. no. of DPUs
- G.1X nodes is 299
- G.2X nodes is 149

### File grouping
When no. input partitions is high, above formulae can result in very large DPUs requirements, higher that max. allowed. 

For these scenarios, Glue provides following options
groupFiles: inPartition, acrossPartition
groupSize: no. of bytes 

### Glue Worker types
|Worker type|# DPUs|# Executors|vCPU|RAM|EBS|
|-|-|-|-|-|-|
|Standard|1|2|4|16 GB|50 GB|
|G.1X|1|1|4|16 GB|64 GB|
|G.2X|2|1|8|32 GB|128 GB|




