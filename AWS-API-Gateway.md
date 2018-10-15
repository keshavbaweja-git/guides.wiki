# Benefits
1. Authorization and access control 
2. Traffic management
3. Monitoring and analytics
4. API Version management
5. SDK generation

# Pricing Components
1. No. of API calls
2. Data transferred out
3. Caching

# Controlling access to API
## Authorization Types
|Authorization Type|Description|
|------------------|-----------|
|NONE|Open access|
|AWS_IAM|IAM Permission model|
|CUSTOM|Custom or Lambda authorizer|
|COGNITO_USER_POOLS||

## 1. Use IAM permisssions
### 1.1 Use IAM permissions to invoke an API
- Set authorizationType to IAM on method's signature
- Create a policy document for access control to api methods
- Attach the policy document to user/group/role
- Policy Document Format

|Policy Component|Value|
|----------------|-----|
|Effect|Allow, Deny|
|Action|execute-api:Invoke, execute-api:InvalidateCache|
|Resource|arn:aws:execute-api:_region:account-id:api-id/stage-name/HTTP-VERB/resource-path-specifier_|

## 2. Use Amazon Cognito User Pools
- Create a Cognito User Pool
- Create an authorizer of type `COGNITO_USER_POOLS` 
- Attach the authorizer to API methods
- API user signs in against Amazon Cognito User Pool
- Cognito user pool return OpenId tokens- identity, access and refresh tokens to user
- User invokes API method passing in the identity or access token in `Authorization` header