```
fields @timestamp, @message
| filter @logStream = "log-stream-name"
| sort @timestamp asc
| limit 200

fields @timestamp, @message
| filter @message like 'parameter' 
| sort @timestamp desc
| limit 20

fields @timestamp, @message
| filter kubernetes.container_name="proddetail"
| sort @timestamp desc
| limit 20

fields @timestamp, @message
| filter kubernetes.container_image="646297494209.dkr.ecr.ap-southeast-1.amazonaws.com/eks-app-mesh-demo/catalog_detail:1.0"
| sort @timestamp desc
| limit 20
```