CloudWatch offers basic monitoring and detailed monitoring. For basic monitoring, data is available automatically in 5-minute periods at no charge. For detailed monitoring, data is available in 1-minute periods for an additional charge.

Amazon RDS uses Amazon SNS to provide notification when an RDS event occurs. These notifications can be in any notification form that is supported by Amazon SNS for an AWS Region, such as an email message, a text message, or a call to an HTTP endpoint.

For CloudWatch agent to push logs to CloudWatch, EC2 Instance profile must be associated with an IAM role that has appropriate permissions.

Amazon ElastiCache cluster does not have ASGs associated. Nodes can be added or removed by cli/console.

When an EBS-backed instance that is scheduled for a maintenance event is stopped and restarted, AWS will restart the instance on different hardware that does not require maintenance.

The required-tags managed rule will report on resources that are not tagged according to the definitions that are set within the AWS Config rule. However, the rule is not connected to the tag policy that is set on the organization level.

Amazon EventBridge (Amazon CloudWatch Events) can check for noncompliant resources according to the organization policy that is in place. You can use EventBridge (CloudWatch Events) to monitor when noncompliant tags are introduced.