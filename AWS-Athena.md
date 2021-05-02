### Workgroups
- IAM identity based policies with resource level permissions control who can run queries in a workgroup
- Athena publishes workgroup query metrics to CloudWatch logs
- Metrics in CloudWatch can be used to trigger alarms on a SNS topic

### Tagging resources
- Athena workgroups and catalogs are taggable resources
- Queries in Athena can't be tagged
- Use tags to associate custom meta data with Athena resources
- Can be used for tagging owners, purpose of workgroup
- IAM controls which users have permissions to create, edit and delete tags
- Tag based IAM control policies can be defined to control the actions that can be executed against a workgroup or catalog

### Considerations and limitations
- Stored procedures and parameterized queries are not supported
- Maximum number of partitions that can be created with CTAS is 100, there is a workaround for this
- Update statements are not supported
- Presto federated connectors are not supported, use Athena Federated Query instead
- Parquet columns with complex data types - entire row is read rather than the individual column. This issue is only present in Athena Engine Version 1
- Querying data in S3 Glacier and S3 Glacier Deep Archive storage classes is not supported. Querying does not work even if objects have been restored in these storage classes. Objects need to be moved for S3 Standard storage class to make them queryable.
- Size of a single row can't exceed 32 MB
- Athena limits runtime of each query to 30 mins. Queries that exceed this threshold are automatically cancelled by Athena without charge, query can also fail when it runs out of memory or a node crashes.


### Query optimization
- Avoid single large files
- Read a smaller amount of data at once
- Avoid having too many columns
- Avoid large query outputs
- Avoid large number of small files
- Avoid scanning entire table












