### Architecture
AWS KMS is a tiered service consisting of web-facing AWS KMS hosts and a tier of HSMs. Cryptographic operations are performed on a distributed fleet of FIPS 140-2 validated hardware security modules (HSMs). The AWS KMS HSM is a multichip standalone hardware cryptographic appliance designed to provide dedicated cryptographic functions. AWS KMS hosts only allow TLS with a ciphersuite that provides perfect forward secrecy. AWS KMS authenticates and authorizes your requests using the same credential and policy mechanisms of AWS Identity and Access Management (IAM) that are available for all other AWS API operations.

### S3 SSE KMS - Encrypt
```
@startuml

autonumber
S3 -> KMS: GenerateDataKeyWithPlainText (KeyId)
KMS --> S3: [PlainTextDataKey, EncryptedDataKey]

S3 -> S3: Encrypt data with PlainTextDataKey
S3 -> S3: Remove PlainTextDataKey from memory

S3 -> S3: Store encrypted object with EncryptedDataKey as metadata

@enduml
```
![s3-sse-kms-encrypt](https://user-images.githubusercontent.com/16498005/158563567-7a4592a5-aa35-4ebc-a0ff-92d2a018f996.png)


### S3 SSE KMS - Decrypt
```
@startuml

autonumber
S3 -> KMS: DecryptDataKey (KeyId,  EncryptedDataKey)
KMS --> S3: [PlainTextDataKey]

S3 -> S3: Decrypt data with PlainTextDataKey
S3 -> S3: Remove PlainTextDataKey from memory

@enduml
```
![s3-sse-kms-decrypt](https://user-images.githubusercontent.com/16498005/158563587-b5ae28e8-686b-4400-8f73-9aba1ef05063.png)

