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
- Replace inefficient polling mechanism

  Polling results in resource wastage and delays in inter-service communication

- Replace webhooks

  Webhooks add complexity of custom authentication and authorization flows. 

- Reduce complexity, increase agility

  Break down a monolith into a collection of loosely coupled event based services. Each service can be independently developed and deployed.

  Add buffers between services, remove complexity of retries, circuit breaker logic implemented in synchronous, tighly coupled architectures.

- Improve scalability and extensibility

  Scale services independently, add new services as required.

### Trade offs of event driven architecture
- Variable latency

  Event driven architecture comprises of multiple independent services communicating over a network, this introduces variable latency into architecture. 

  This architecture is not suitable for workloads like high-frequency trading or RPA applications that require consistent, low-latency (sub-millisecond) performance.

- Eventual cosistency
  
  Event driven architectures are eventually consistent as an event flows through different services. Transaction management needs to be handled differently in comparison to a monolithic architecture. 

  Many workloads include a combination of eventually consistenet and strongly consistent requirements. AWS Services like DynamoDB have support for strongly consistent behavior at cost of higher latency and increased resource usage.

- Returning value to caller

  Event driven architectures by their nature are not designed for a request-response integration pattern. This might not be suitable for interactive clients of the system.

- Increased complexity of monitoring & debugging 
 
  Effective log management and monitoring solution is required for event driven architecture. AWS CloudWatch provides these capabilities.

  AWS X-Ray provides distributed tracing capability.

