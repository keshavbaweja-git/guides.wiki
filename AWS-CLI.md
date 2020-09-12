### EKS
```
# List clusters
aws eks list-clusters
aws eks describe-cluster --name <cluster-name>
aws eks list-nodegroups --cluster-name <cluster-name>
aws eks describe-nodegroup --nodegroup-name <nodegroup-name> --cluster-name <cluster-name>

```