## Clusters
1. Clusters are region specific.
1. A cluster may contain mix of tasks hosted on different launch types.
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
1. A default capacity provider strategy is associated with a cluster.
1. A service may be updated to use a capacity provider strategy rather than a launch type.

## Fargate capacity provider
1. Not supported for Windows containers and Linux arm64 architectures
1. Reserved capacity providers that can be associated/disassociated from a cluster
1. When tasks are stopped, event notification is sent to Amazon EventBridge.
1. When tasks are stopped due to Spot interruption, a two minute warning is sent before the task is stopped. SIGTERM is sent to container and a task state change event is sent to EventBridge. ECS `stopTimeout` has a default value of 30 seconds. 

## Networking
1. AWSVPC mode
1. Bridge mode
1. Host mode

https://docs.aws.amazon.com/AmazonECS/latest/bestpracticesguide/networking-networkmode.html
