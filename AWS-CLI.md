### EKS
```
# List clusters
aws eks list-clusters
aws eks describe-cluster --name <cluster-name>
aws eks list-nodegroups --cluster-name <cluster-name>
aws eks describe-nodegroup --nodegroup-name <nodegroup-name> --cluster-name <cluster-name>
```
### EC2
```
aws ec2 describe-vpcs
aws ec2 describe-subnets
aws ec2 describe-subnets --query "Subnets[*].{SubnetId:SubnetId,AvailaibilityZone:AvailabilityZone}" --output text

aws ec2 describe-subnets \
--filter "Name=availability-zone,Values=eu-west-1b" \
--query "Subnets[*].{SubnetId:SubnetId,AvailabilityZone:AvailabilityZone}"  \
--output text

aws ec2 describe-subnets \
--filters "Name=tag-key,Values=<tag-value>" \
--query 'Subnets[*].{SubnetId:SubnetId,Name:Tags[?Key==`Name`]|[0].Value}' \
--output table

aws ec2 describe-subnets \
--filter "Name=tag-key,Values=kubernetes.io/cluster/polaris-nonprod-eu-west-1-eks-01" \
--query "Subnets[*].{SubnetId:SubnetId,AvailabilityZone:AvailabilityZone,Tags:Tags}"  \
--output json
```
### STS
```
aws sts get-caller-identity
```