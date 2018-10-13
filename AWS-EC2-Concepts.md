# Root Device Volume
- **Root device volume** contains the image used to boot the instance.
- Root device volume can be 
  - **Instance store volume** with AMI loaded from S3 bucket
    - By default, Instance store volume is deleted when instance is terminated
  - **EBS volume** with AMI loaded from EBS snapshot
- Instance store backed instance

![](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/images/instance_store_backed_instance.png)

- EBS backed instance
![](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/images/ebs_backed_instance.png)

# Storage

![](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/images/architecture_storage.png)