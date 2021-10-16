- There are service limits on AWS Config Aggregator.
- DynamoDB Streams can have at most two active consumers.
- CloudWatch logs aren't a valid target in CloudWatch Events.
- ASG Target Tracking Policy does not support Average Memory Utilization as a default metric, as this metric is not published to CloudWatch Events. Supported metrics - Avg. CPU, Avg. network in/out, ALB request counts/target.
- AWS Support Plans - Basic, Business, Enterprise
- "pivotal" user is considered the superuser in Chef, and has full permissions, it is not a member of any organization, including the default organization that is used in AWS OpsWorks for Chef Automate. Add the "pivotal" user to the default organization by running knife opc. 
- Aurora endpoint types
  - Cluster
  - Reader
  - Custom
  - Instance
- A SSL certificate can be attached to a Cloudfront distribution. CloudFront distribution supports wildcard certificates
- RDS Aurora Postgres offers lower replication lag than RDS Postgres
- RDS Aurora Postgres offers 15 read replicas, RDS Postgres offers 5 read replicas
- By default, Codepipeline uses AWS managed key for encryption. This AWS managed key can't be changed or deleted.
- You can configure Codepipeline to use a Customer managed KMS key. This Customer managed key can be changed or rotated as required.
- Error handling in Step Functions - define Retry which is an array of Retriers. A Retries is defined as
  - ErrorEquals (an array of error names)
  - IntervalSeconds
  - MaxAttempts
  - BackoffRate
- Billing Alarm
  1. Enable Billing Alerts, to monitor AWS estimated charges
  2. Create billing alarm using metric EstimatedCharges
  3. Configure billing alarm to publish a notification to SNS when EstimatedCharges is above threshold
  4. Create email subscriptions against the SNS topic
- CloudWatch metric retention schedule
  - Resolution < 60 seconds: 3 hours
  - Resolution = 60 seconds: 15 days
  - Resolution > 5 mins: 63 days
  - Resolution > 1 hours: 15 months
- CloudWatch metric minimun resolution = 1 second
- CloudWatch metrics can't be deleted by users, they expire based on retention schedule
- Use CloudWatch Unified Agent to stream logs from EC2 instances to CloudWatch Logs
- SecretManager quotas by region
  - Secrets: 40,000
  - Versions of a secret: ~100
  - Staging Labels attached across all versions of a secret: 20
  - Versions attached to a label at the same time: 1
  - Length of a secret value: 65,536 bytes
  - Length of resource-based policy: 20,480 characters
  - DescribeSecret + GetSecretValue: 5,000/sec
- SAM Deployment Preference - Type
  - Canary - Traffic is shifted in two increments
  - Linear - Traffic is shifted in equal increments with equal intervals
  - All-at-once
- SAM Deployment Preference - Alarms
  - A list of alarms that are monitored. During deployment, if any of these alarms is triggered deployment is rolled back.
- SAM Deployment Preference - Hooks
  - PostTraffic - Lambda function that is invoked post traffic shifting. Can be used to run integration tests. Must return Success/Failure to CodeDeploy. CodeDeploy invokes hook function asynchronously.
  - PreTraffic - Lambda function to test new Lambda version before any traffic has been shifted.
- Step Functions is designed to run workflows that have a finite duration and number of steps. Executions have a maximun duration of 1 year and a maximun of 25,000 events.
- Step Functions best practices
  - Use timeouts to avoid stuck executions
  - Use Amazon S3 ARNs instead of passing large payloads
  - Avoid reaching history quota
  - Handle Lambda service exceptions
  - Avoid latency when polling for activity tasks
    - Have at least 100 open polls per activity ARN at each point in time
    - Implement pollers as separate threads in activity worker implementation
  - Choosing Standard or Express Workflows
  - Amazon CloudWatch Logs resource policy size restrictions  
- Activities are an AWS Step Functions feature that enables you to have a task in your state machine where the work is performed by a worker that can be hosted on Amazon Elastic Compute Cloud (Amazon EC2), Amazon Elastic Container Service (Amazon ECS), mobile devices—basically anywhere. 
- In AWS Step Functions, activities are a way to associate code running somewhere (known as an activity worker) with a specific task in a state machine. You can create an activity using the Step Functions console, or by calling CreateActivity. This provides an Amazon Resource Name (ARN) for your task state.
- An activity worker can any application that can make an HTTP connection, hosted anywhere. When Step Functions reaches an activity task state, the workflow waits for an activity worker to poll for a task. An activity worker polls Step Functions by using GetActivityTask, and sending the ARN for the related activity. GetActivityTask returns a response including input (a string of JSON input for the task) and a taskToken (a unique identifier for the task). After the activity worker completes its work, it can provide a report of its success or failure by using SendTaskSuccess or SendTaskFailure. These two calls use the taskToken provided by GetActivityTask to associate the result with that task.
- AWS Step Functions offers Standard Workflows as the default workflow type, with the option to choose Express Workflows. You can choose Standard Workflows when you need long-running, durable, and auditable workflows, or Express Workflows for high-volume, event processing workloads. Your state machine executions will behave differently, depending on which Type you select. The Type you choose cannot be changed after your state machine has been created. 
CloudWatch Logs resource policies are limited to 5120 characters. When CloudWatch Logs detects that a policy approaches this size limit, it automatically enables log groups that start with /aws/vendedlogs/.
- When you create a state machine with logging enabled, Step Functions must update your CloudWatch Logs resource policy with the log group you specify. To avoid reaching the CloudWatch Logs resource policy size limit, prefix your CloudWatch Logs log group names with /aws/vendedlogs/. When you create a log group in the Step Functions console, the log group names are prefixed with /aws/vendedlogs/states. For more information, see Enabling Logging from Certain AWS Services. 
- When a Step Functions state reports an error, the default course of action for AWS Step Functions is to log the error and perform a single retry after 1 second. If that doesn't succeed, AWS Step Functions will fail the execution entirely.
- The AWS X-Ray daemon is a software application that listens for traffic on UDP port 2000, gathers raw segment data, and relays it to the AWS X-Ray API. The daemon works in conjunction with the AWS X-Ray SDKs and must be running so that data sent by the SDKs can reach the X-Ray service.
- On AWS Lambda and AWS Elastic Beanstalk, use those services' integration with X-Ray to run the daemon. Lambda runs the daemon automatically any time a function is invoked for a sampled request. On Elastic Beanstalk, use the XRayEnabled configuration option to run the daemon on the instances in your environment. 
- To run the X-Ray daemon locally, on-premises, or on other AWS services, download it, run it, and then give it permission to upload segment documents to X-Ray.  
- A CloudWatch event can be used to route CodeBuild, CodeCommit, CodeDeploy, CodePipeline, and other Code Suite notifications to CodeStar Notifications.
- CloudWatch supports AWS Console Sign-in as an event source. This source supports
  - Console sign in events
  - AWS API calls via CloudTrail
- To visualize and alarm based on failed login attempts to EC2 instances
  - Install CloudWatch Unified agent on EC2 instances
  - Stream logs to CloudWatch Logs
  - Create a metric filter based on log events
  - Visualize and create an alarm based on metric
- AWS Lambda doesn’t provide a built-in metric for memory usage but you can set up a CloudWatch metric filter. You can set up a custom CloudWatch metric filter using a pattern that includes 'REPORT', 'MAX', 'Memory' and 'Used:'.
- The AWS Lambda console provides monitoring graphs for Invocations, Duration, Error count and success rate (%), Throttles, IteratorAge and DeadLetterErrors.
- You should always use the Kinesis Producer Library (KPL) when writing code for Kinesis where possible, due the Performance Benefits, Monitoring and Asynchronous performance. Also check GetShardIterator, CreateStream and DescribeStream Service Limits. Use PutRecords operation to publish multiple records in a batch for higher throughput.
- Records being read slowly off Kinesis Stream - this could be caused if maxRecords value for GetRecords call is set low. Other reason could be inefficient/slow consumer logic that processes records batch.
- Records skipped while being processed by a consumer - processRecords calls have unhandled exceptions.
- AWS SSO + Microsoft AD
  - Ensure the number of AWS SSO permission sets are less than 500 and you have no more than 1500 AD groups.
  - AWS Organisations and the AWS Managed Microsoft AD must be in the same account and the same region.
  - You can use the User Principal Name (UPN) or the DOMAIN\UserName format to authenticate with AD, but you can't use the UPN format if you have two-step verification and Context-aware verification enabled.
- Elastic Beanstalk environment configuration precedence during environment creation -
  1. Settings applied directly on CLI/Console/API
  2. Settings from saved configuration file, if specified under .elasticbeanstalk/saved_configs
  3. Configuration file under .ebextensions folder
  4. Default values
- The AWS::AutoScaling::AutoScalingGroup resource uses the UpdatePolicy attribute to define how an Auto Scaling group resource is updated when the AWS CloudFormation stack is updated. If you don't have the correct settings configured for the UpdatePolicy attribute, your rolling update can produce unexpected results.
- AutoScalingRollingUpdate policy controls how AWS CloudFormation handles rolling updates for an Auto Scaling group. This common approach keeps the same Auto Scaling group, and then replaces the old instances based on the parameters that you set.
- AutoScalingReplacingUpdate policy enables you to specify whether AWS CloudFormation replaces an Auto Scaling group with a new one or replaces only the instances in the Auto Scaling group. 
- Access logging is an optional feature of ELB which is disable by default. After you enable access logging, ELB captures the logs are stores them in S3 bucket that you specify.
- How to encrypt an attached EBS volume? 
  - Option 1 - Create encrypted destination volume. Attach destination volume to the EC2 instance which has un-encrypted source volume attached. Bulk copy files from source volume to destination volume.
  - Option 2 - Create a snapshot of un-encrypted volume. The created snapshot is un-encrypted. Copy the snapshot with encryption configurations specified to create an encrypted snapshot. Mount the new encrypted snapshot as a new encrypted volume.
- CodeCommit Notification rules support SNS and ChatBox as targets
- CodeCommit Triggers support SNS and Lambda as targets
- CodeBuild build environment Docker images are available for - Amazon Linux 2, Ubuntu 18.04, Windows Server Core 2019.
- You can use Amazon SNS to send notification messages to one or more HTTP or HTTPS endpoints. When you subscribe an endpoint to a topic, you can publish a notification to the topic and Amazon SNS sends an HTTP POST request delivering the contents of the notification to the subscribed endpoint. When you subscribe the endpoint, you choose whether Amazon SNS uses HTTP or HTTPS to send the POST request to the endpoint.
- SNS supports SNI, Basic and Digest Access Authentication for HTTPS subscriber endpoints 
- Enable MFA delete on a versioned S3 bucket to provide additional layer of protection.
- Control access to S3 bucket by defining a bucket resource policy that limits access to specified IAM roles.
- ASG lifecycle hooks - Pending:Wait, Pending:Proceed, Terminating:Wait, Terminating:Proceed
- Default ASG termination policy selects an instance for termination as below -
  - Balance no. of instances in AZs, select an instance that is not protected from scale in from AZ with highest no. of instances. 
  - Terminate the instance that was launched with oldest Launch Template or Launch Configuration
  - Terminate the instance closest to next billing hour
- CodeDeploy: Application => Deployment Group => Application revision (AppSpec) => Deployment
- Elastic Beanstalk environment types
  - Load-balanced, scalable
  - Single instance
  - Worker environment - SQS Queue + Worker Daemon
- ASG Process: AddToLoadBalancer
  Amazon EC2 Auto Scaling launches the instances but does not add them to the load balancer target group or Classic Load Balancer. When you resume the AddToLoadBalancer process, it resumes adding instances to the load balancer when they are launched. However, it does not add the instances that were launched while this process was suspended. You must register those instances manually. 
- Elastic Beanstalk container commands
  Container commands run after the application and web server have been set up and the application version archive has been extracted, but before the application version is deployed. The specified commands run as the root user, and are processed in alphabetical order by name. Container commands are run from the staging directory, where your source code is extracted prior to being deployed to the application server. Any changes you make to your source code in the staging directory with a container command will be included when the source is deployed to its final location. 
  You can use leader_only to only run the command on a single instance, or configure a test to only run the command when a test command evaluates to true. Leader-only container commands are only executed during environment creation and deployments, while other commands and server customization operations are performed every time an instance is provisioned or updated. Leader-only container commands are not executed due to launch configuration changes, such as a change in the AMI Id or instance type. 
- CodePipeline Source Provider
  - Bitbucket
  - S3
  - ECR
  - CodeCommit
- CodePipeline Build Provider
  - Jenkins
  - CodeBuild
- CodePipeline Deploy Provider
  - S3
  - OpsWorks
  - CloudFormation
  - CodeDeploy
- EBS Volume Initialization 
  Empty EBS volumes receive their maximum performance the moment that they are created and do not require initialization (formerly known as pre-warming).
  For volumes that were created from snapshots, the storage blocks must be pulled down from Amazon S3 and written to the volume before you can access them. This preliminary action takes time and can cause a significant increase in the latency of I/O operations the first time each block is accessed. Volume performance is achieved after all blocks have been downloaded and written to the volume. 
- AWS::CloudFormation::Stack - CloudFormation Nested Stacks
- Monitoring based on logging
  CloudWatch Agent => CloudWatch Log Group, Stream and Events => Metric Filter => Alarm => SNS => Email
- CodePipeline failure notifications
  CloudWatch Event Rule with CodePipeline events as Source and SNS as topic
- CodeStar provides an integrated environment comprised of AWS services for project development. Based on CodeStar template used, the toolchain might include source control, build, deployment.














