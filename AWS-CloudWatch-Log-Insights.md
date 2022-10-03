```
fields @timestamp, @message
| filter @logStream = "log-stream-name"
| sort @timestamp asc
| limit 200

fields @timestamp, @message
| filter @message like 'parameter' 
| sort @timestamp desc
| limit 20
```