# Cost optimisation
- Monitor, measure and analyse spend
  - AWS Billing and Cost Management
  - Cost Explorer
- Stop unused EC2 instances
  - EBS backed EC2 instances can be stopped
  - Instance store backed EC2 instances can't be stopped, but can be terminated
- AutoScaling
  - Automate auto scaling
- Reserved instances
  - Purchase EC2 capacity for 1yr/3yrs
  - Partial/full upfront payment
- Spot instances 
  - Purchase surplus AWS capacity at cheaper rates
  - Can be reclaimed by AWS with two minutes notice
- Leverage AWS Lambda - function as service
  - Pay by usage
  - Analyse and minimise IO wait time in function execution
  - Multiple external network call should executed in parallel
  - Use Step Functions to build state machine and event based workflow
- Leverage caching
  - CloudFront
  - Avoid calls to DynamoDB, RDS with cache implementation
- S3 Storage tiering
  - Standard, IA, IA One Zone, Glacier
- AWS Savings Plan
  - New, flexible pricing model
  - EC2, Fargate
  - Commit to consistent usage
  - Compute Savings Plans across
    - Regions
    - Instance Family
    - OS
    - EC2/Fargate
    - Tenancy
  - EC2 Savings Plan
    - AZ
    - Instance size 
    - OS
    - Tenancy

  




