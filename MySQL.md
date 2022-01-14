### Load archive into DB
```
aws s3 cp s3://aws-data-analytics-workshops/lake-formation-workshop/sampledata/tpc.backup /tmp/

gunzip < /tmp/tpc.backup \
| mysql -h ********.rds.amazonaws.com -P 3306 -u tpcadmin -p tpc2
```