### Improving Spark Performance With Amazon S3
#### Use S3 Select with Spark
* S3 Select allows applications to retrieve only a subset of data from an object. For Amazon EMR, the computational work of filtering large data sets for processing is "pushed down" from the cluster to Amazon S3, which can improve performance in some applications and reduces the amount of data transferred between Amazon EMR and Amazon S3.
* S3 Select is supported with CSV and JSON files using s3selectCSV and s3selectJSON values to specify the data format
#### Use EMRFS S3-optimized Committer
- The EMRFS S3-optimized committer is an alternative OutputCommitter implementation that is optimized for writing files to Amazon S3 when using EMRFS.
- The committer is used when 
  - Spark SQL, DataFrames, or Datasets API is used to write Parquet files
  - Multipart upload is enabled in EMR 
- The committer is not used under the following circumstances:
  - When writing to HDFS
  - When using the S3A file system
  - When using an output format other than Parquet, such as ORC or text
  - When using MapReduce or Spark's RDD API

### AWS Glue Pricing
- Crawlers and ETL jobs - hourly rate, billed by the second
- AWS Glue Data Catalog -  monthly fee for storing and accessing the metadata. The first million objects stored are free, and the first million accesses are free. 
- Development endpoint - hourly rate, billed per second. 
- AWS Glue DataBrew, the interactive sessions are billed per session and the DataBrew jobs are billed per minute. 
- AWS Glue Schema registry is offered at no additional charge