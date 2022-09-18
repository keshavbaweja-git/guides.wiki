```
fields @timestamp, @message
| filter @logStream = "log-stream-name"
| sort @timestamp asc
| limit 200
```