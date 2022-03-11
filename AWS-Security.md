## Detection
### Amazon GuardDuty
A threat detection service that continuously monitors your AWS accounts and workloads for malicious activity and delivers detailed security findings for visibility and remediation. GuardDuty uses integrated threat intelligence sources, ML and anomaly detection techniques to identify and prioritize potential threats. Once activated, GuardDuty produces threat findings in following four areas – compromised EC2 instances, anomalous, malicious and unauthorized IAM activity, compromised S3 buckets, compromised EKS clusters.

### AWS Config
Provides a detailed view of configuration of an AWS resource in your AWS accounts along with its relationship to other AWS resources and a timeline view. With AWS Config Rules and Conformance Packs configuration of AWS resources can be evaluated for compliance and auto-remediated in case of non-compliance. E.g. a Config rule can check if EBS encryption is enabled by default in your AWS account, and if not remediate it by enabling this configuration in the account. 

### AWS CloudTrail
Records actions taken by IAM user/role or an AWS service in an AWS account. These actions could have been initiated by AWS Management Console, AWS CLI, SDKs or APIs. AWS CloudTrail enables operational and risk auditing in your account.

### Amazon SecurityHub

## Infrastructure Protection
### AWS Shield 
A managed Distributed Denial of Service (DDoS) protection service with always-on detection and automated mitigations to minimize application downtime and latency. Offered in two tiers, AWS Standard provides protection from common layer 3 and 4 attacks. AWS 
