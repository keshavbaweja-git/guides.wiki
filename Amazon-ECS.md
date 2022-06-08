## Clusters
1. Clusters are region specific.
1. A cluster may contain mix of task hosted on different launch types.
1. ECS Launch Types - Fargate, EC2, External

## Capacity Providers
1. A cluster may contain mix of both Auto Scaling and Fargate capacity providers
1. A capacity provider strategy can include only one type of capacity provider.
1. FARGATE and FARGATE_SPOT are reserved capacity providers that can be associated with your ECS cluster
1. EC2 Capacity Provider
   1. Name
   1. Auto Scaling Group
   1. Managed scaling and termination settings
1. A capacity provider strategy is specified when creating a service or running a task
