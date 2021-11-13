## AWS Inspector APIs
- create-assessment-template
- create-assessment-target
- start-assessment-run
- stop-assessment-run

## AWS KMS APIs
- sign: Sign a message/message digest using private key of an asymmetric key

## S3 Condition keys that can be used in a Bucket policy
- `aws:SourceVpce`

## S3 Condition keys that can be used in an IAM/SCP policy
- `aws:RequestTag/${TagKey}`
- `aws:TagKeys`
- `aws:ResourceTag/${TagKey}`
- `s3:LocationConstraint`
- `s3:RequestObjectTag/<key>`
- `s3:RequestObjectTagKeys`
- `"s3:x-amz-server-side-encryption": "AES256"`
- `"s3:x-amz-server-side-encryption": "aws:kms"`

## AWS EC2 API
- import-key-pair (imports a third party public key into AWS, not on an EC2 instance)

## AWS KMS Key Policy Conditions
1/ `kms:ViaService`

### AWS Encryption SDK
AWS Encryption SDK is a client-side encryption library designed to make it easy for everyone to encrypt and decrypt data using industry standards and best practices. It enables you to focus on the core functionality of your application, rather than on how to best encrypt and decrypt your data. The AWS Encryption SDK is provided free of charge under the Apache 2.0 license. 
Data key caching stores data keys and related cryptographic material in a cache. When you encrypt or decrypt data, the AWS Encryption SDK looks for a matching data key in the cache. If it finds a match, it uses the cached data key rather than generating a new one. Data key caching can improve performance, reduce cost, and help you stay within service limits as your application scales. 

## Connect to EC2 Linux in case of lost private key
If you lose the private key for an EBS-backed instance, you can regain access to your instance. You must stop the instance, detach its root volume and attach it to another instance as a data volume, modify the authorized_keys file with a new public key, move the volume back to the original instance, and restart the instance.

## Windows EC2 - reset Administrator password
If you have access to private key of the key pair that was used to launch the instance,
- Use EC2Launch service for Windows Server 2016 or later
- Use EC2Config service gor Window Server 2012 R2 or earlier
- Use AWS Systems Manager `AWSSupport-ResetAccess` Automation document

## Windows EC2 - lost private key
- Option 1: You can use AWS Systems Manager `AWSSupport-ResetAccess` Automation document.
- Option 2: You can create an Amazon Machine Image (AMI) of the existing instance, launch a new instance, and then select a new key pair.

## KMS keys rotation
- Customer managed: 1 year automated, if enabled
- AWS managed: 3 years automated
- AWS owned: Varies

## KMS: import key material
1/ Create `Symmetric` AWS Key with no key material. KMS key's origin value will be set to `EXTERNAL`. When AWS KMS generates key material, origin value is set to `AWS_KMS`. A KMS key with no key material is in the `pending import` state and is not available for use. 
```
aws kms create-key --origin EXTERNAL
```
2/ Download public key and import token. Import token is valid for 24 hours.
3/ Generate key material. Encrypt key material and import token using public key downloaded in step 2.
4/ Import the encrypted key material, import token will also need to be specified
5/ Deleting imported key material: When you import key material, you can specify an expiration date. When the key material expires, AWS KMS deletes the key material and the AWS KMS key becomes unusable. You can also delete key material on demand. Key state changes to `pending import` once key material has been deleted.

## KMS: multi-Region keys
AWS KMS supports multi-Region keys, which are AWS KMS keys in different AWS Regions that can be used interchangeably – as though you had the same key in multiple Regions. Each set of related multi-Region keys has the same key material and key ID, so you can encrypt data in one AWS Region and decrypt it in a different AWS Region without re-encrypting or making a cross-Region call to AWS KMS. 

Like all KMS keys, multi-Region keys never leave AWS KMS unencrypted. You can create symmetric or asymmetric multi-Region keys for encryption or signing, and create multi-Region keys with imported key material or key material that AWS KMS generates. You must manage each multi-Region key independently, including creating aliases and tags, setting their key policies and grants, and enabling and disabling them selectively. You can use multi-Region keys in all cryptographic operations that you can do with single-Region keys. 

You can use multi-Region keys with client-side encryption libraries, such as the AWS Encryption SDK, the DynamoDB Encryption Client, and Amazon S3 client-side encryption.

Multi-Region keys are not global. You create a multi-Region primary key and then replicate it into Regions that you select within an AWS partition. Then you manage the multi-Region key in each Region independently. Neither AWS nor AWS KMS ever automatically creates or replicates multi-Region keys into any Region on your behalf. AWS managed keys, the KMS keys that AWS services create in your account for you, are always single-Region keys.

You cannot convert an existing single-Region key to a multi-Region key. This design ensures that all data protected with existing single-Region keys maintain the same data residency and data sovereignty properties.

For most data security needs, the Regional isolation and fault tolerance of Regional resources make standard AWS KMS single-Region keys a best-fit solution. However, when you need to encrypt or sign data in client-side applications across multiple Regions, multi-Region keys might be the solution. 

## Provide access to 3rd party AWS account
1/ Create a cross account role that can be assumed by 3rd party account.
2/ While creating cross account role, mandate that 3rd party account provide an `EXTERNAL_ID`
3/ Provide cross account role ARN to 3rd party account


## IAM Access Advisor APIs
```
aws iam generate-service-last-accessed-details \
--arn <arn of user/group/role/policy>

aws iam get-service-last-access-details \
--job-id <job id returned by generate-service-last-accessed-details>

aws iam get-service-last-accessed-details-with-entities \
--job-id <job id returned by generate-service-last-accessed-details> \
--service-namespace <service-name, like lambda>
```






























