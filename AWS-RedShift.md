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