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

## FireLens
1. FireLens can route logs to AWS services and APN services as destination for log storage. FireLens provides an abstraction for Fluentd and Fluent Bit.

## Sensitive data
1. ECS offers seamless integration with Secrets Manager and SSM Parameter Store for accessing sensitive data, which can be injected as environment variables in containers or in task definition attributes.

## IAM roles
1. Execution Role - IAM role for ECS agent
1. Task Role - IAM role for ECS task
1. Container Instance Role - ecsInstanceRole (service role)
 
## ECS Account level settings
1. CloudWatch Container Insights
1. AWS VPC Trunking
1. Dual Stack

## Service scheduler strategies
1. REPLICA
1. DAEMON (not supported for Fargate launch type)
1. EventBridge scheduled event

## Task placement strategies
1. binpack
1. random
1. spread

https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-placement-strategies.html

## Task placement constraints
1. distinctInstance
1. memberOf
1. ecs.os-family

## Deployment - Rolling update
1. Currently running tasks are replaced with new tasks
1. minimumHealthyPercent - lower limit on no. of tasks that should be running during a deployment, expressed in percentage
1. maximumPercent - upper limit on number of tasks that should be running during a service deployment
1. Supports deployment circuit breaker - Can't be used with Classic LB, is not triggered if service deployment has at least one successfully running task.

## Deployment - Blue/Green
1. Canary - two increments
1. Linear - equal increments with equal interval between increments
1. All at once

## Application Auto Scaling
1. ECS Service can be configured as "AWS::ApplicationAutoScaling::ScalableTarget"
1. "AWS::ApplicationAutoScaling::ScalingPolicy" allows a Target Tracking or Step Scaling policy to be associated with a scalable target
 
