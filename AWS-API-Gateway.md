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
