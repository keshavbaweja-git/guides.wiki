Types of Serverless applications - 

1. Web applications

   Serve the frontend code via Amazon S3 and CloudFront or automate full deployment and hosting services with AWS Amplify

2. Web and mobile backends
 
   API Gateway provides API endpoints for frontend code to invoke backend services. Amazon Cognito or APN partners like Auth0 provide integrated authentication and authorization. 

3. Data processing

   AWS Glue for managed Hadoop, Spark environment.
   AWS Athena for serverless big data query capability.
   Stream processing with AWS Kinesis and Lambda

4. IOT workloads

Lambda is on-demand, **serverless** compute service that runs custom code in response to **events**. Many AWS services generate events and can act as **event source** for Lambda invocations. Examples of events that can invoke Lambda -
- S3 Put/Delete event
- HTTP request via API Gateway
- Schedule managed by EventBridge rule
- IOT event

Lambda function invocations are limited to **15 mins** in duration.

Events passed to Lambda handler functions are JSON objects. These are immutable representation of facts or changes in system state.

Code outside of handler function and that runs before handler function is known as INIT or initialization code. This includes code import libraries and declare and initialize global variables.

### Benefits of event driven architecture
1. Replace inefficient polling mechanism

   Polling results in resource wastage and delays in inter-service communication

2. Replace webhooks

   Webhooks add complexity of custom authentication and authorization flows. 

3. Reduce complexity, increase agility

   Break down a monolith into a collection of loosely coupled event based services. Each service can be independently developed and deployed.

   Add buffers between services, remove complexity of retries, circuit breaker logic implemented in synchronous, tighly coupled architectures.

4. Improve scalability and extensibility

   Scale services independently, add new services as required.

### Trade offs of event driven architecture
1. Variable latency

   Event driven architecture comprises of multiple independent services communicating over a network, this introduces variable latency into architecture. 

   This architecture is not suitable for workloads like high-frequency trading or RPA applications that require consistent, low-latency (sub-millisecond) performance.

2. Eventual cosistency
  
   Event driven architectures are eventually consistent as an event flows through different services. Transaction management needs to be handled differently in comparison to a monolithic architecture. 

   Many workloads include a combination of eventually consistenet and strongly consistent requirements. AWS Services like DynamoDB have support for strongly consistent behavior at cost of higher latency and increased resource usage.

3. Returning value to caller

   Event driven architectures by their nature are not designed for a request-response integration pattern. This might not be suitable for interactive clients of the system.

4. Increased complexity of monitoring & debugging 
 
   Effective log management and monitoring solution is required for event driven architecture. AWS CloudWatch provides these capabilities.

   AWS X-Ray provides distributed tracing capability.

### Design principles for serverless event driven applications
1. Use purpose built AWS services

    |Pattern|AWS Service|
    |-------|-----------|
    |Queue|Amazon SQS|
    |Event bus|Amazon EventBridge|
    |Publish/Subsribe|Amazon SNS|
    |Orchestration|AWS Step Functions|
    |API|Amazon API Gateway|
    |Event streams|Amazon Kinesis|

2. Stateless functions
   
   Lambda functions do not retain any state, data on file-system across invocations.

   Initialization code is used to initialize connections to external data sources, load libraries in the execution environment. These execution environments are reused across invocations, but should not be used to maintain internal state like counters.

3. Lambda function design

   Build concise functions with single responsibility. Lambda functions should not be used for orchestration or worklow management.

   Global scope constants should be modeled as environment variables to allow updates without deployments.

   Secrets or sensitive information should be stored in AWS Secrets Manager or AWS Systems Manager.

4. Adopt event driven design over batch based, polling design solutions.

5. Use AWS Step Functions for Orchestration

   Extract out error handling, routing and branching logic, instead use state machines declared as JSON.

   Reduce complexity of Lambda functions, make workflows more robust and observable, add versioning support for workflows.

6. Handling retries and failures
   Build idempotent functions as these are invoked multiples times to in failure and retry scenarios.

### 
























