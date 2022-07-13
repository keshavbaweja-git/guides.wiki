# Features
1. Authorization and access control 
2. Traffic management
3. Monitoring and analytics
4. API Version management
5. SDK generation
6. Rest, WebSocket APIs

# Pricing Components
1. No. of API calls
2. Data transferred out
3. Caching

# Concepts
## Endpoint Type
1. **Regional** - deployed in a single region
2. **Edge Optimized** - distributed globally over CloudFront network
3. **Private** - accessible only from within the VPC

## Stages
A named environment for hosting the API - prod, beta, test

## Authorizers
1. IAM Authorizer
2. Cognito Authorizer
3. Lambda Authorizer

## Resource Policy
Configure access control to this private API using a Resource Policy.

## Usage Plans
Set throttling and request quota limits on a per-API-key basis

## API Key
Used together with usage plan for throttling and quota limits, is not recommended to be used for authentication and authorization.

# Controlling access to API
## Authorization Types
|Authorization Type|Description|
|------------------|-----------|
|NONE|Open access|
|AWS_IAM|IAM Permission model|
|LAMBDA|Lambda authorizer|
|COGNITO_USER_POOLS||

## 1. Use IAM permissions
### 1.1 Use IAM permissions to invoke an API
- Set authorizationType to IAM on method's signature
- Create a policy document for access control to api methods
- Attach the policy document to user/group/role


|Policy Component|Value|
|----------------|-----|
|Effect|Allow, Deny|
|Action|execute-api:Invoke, execute-api:InvalidateCache|
|Resource|arn:aws:execute-api:region:account-id:api-id/stage-name/HTTP-VERB/resource-path-specifier|

### 1.2 Use Amazon Cognito User Pools
- Create a Cognito User Pool
- Create an authorizer of type `COGNITO_USER_POOLS` 
- Attach the authorizer to API methods
- API user signs in against Amazon Cognito User Pool
- Cognito user pool return OpenId tokens- identity, access and refresh tokens to user
- User invokes API method passing in the identity or access token in `Authorization` header

## Private Integration
- API backend resources reside in a VPC or on-premises and are not available publicly
- A Private Integration uses VPC link to encapsulate communication between API Gateway and targeted VPC resource.
- VPC links allow access to HTTP/HTTPS resources within a VPC without having to deal with advanced network configuration.
- VPC links for REST APIs are built on top of PrivateLink technology where the endpoint service is fronted by an NLB and endpoints are ENIs in consumer VPC with connectivity to endpoint service NLB.
- HTTP APIs are the latest type of API Gateway APIs that are cheaper and faster than REST APIs
- VPC links for HTTP APIs use VPC-to-VPC NAT, which provides a higher level of abstraction.
- A service endpoint in AWS PrivateLink allows for multiple connections to a single endpoint (the NLB), whereas the new approach allows a source VPC to connect to multiple destination endpoints. As a result, a single VPC link can integrate with multiple Application Load Balancers, Network Load Balancers, or resources registered with an AWS Cloud Map service on the customer side:
- [VPC links for HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vpc-links.html) do not require the creation of VPC endpoint services so a Network Load Balancer is not necessary. 
- With VPC Links for HTTP APIs, you can now use an ALB or an AWS Cloud Map service to target private resources. This allows for more flexibility and scalability in the configuration required on both sides.
- Configuring multiple integration targets is also easier with VPC links for HTTP APIs. For example, VPC links for REST APIs can be associated only with a single NLB. Configuring multiple backend endpoints requires some workarounds such as using multiple listeners on the NLB, associated with different target groups. In contrast, a single VPC link for HTTP APIs can be associated with multiple backend endpoints without additional configuration. Also, with the new VPC link, customers with containerized applications can use ALBs instead of NLBs and take advantage of layer-7 load-balancing capabilities and other features such as authentication and authorization.


