# Cluster Modes 
![](https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/images/ElastiCacheClusters-CSN-RedisRepl.png)

# Endpoints
| Type | Endpoint |
| ---- | -------- |
| Single Node Redis (cluster mode disabled) | One endpoint for both reads and writes |
| Multi-Node Redis (cluster mode disabled)  | Primary Endpoint always connects to primary node, <br> use this for all writes <br> Node endpoint points to a specific node, use only for reads |
| Multi-Node Redis (cluster mode enabled) | Configuration Endpoint provides information on Primary and Read/Node endpoints for each shard |
