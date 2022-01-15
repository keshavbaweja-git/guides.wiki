### AWS Load Balancer Controller
- A controller to help manage Elastic Load Balancers for a Kubernetes cluster.
- For Kubernetes Ingress resources it provisions Application Load Balancers. This ALB can be internet-facing or internal. You can also specify the subnets it's created in using annotations.
- For Kubernetes Service resources it provisions Network Load Balancers.
- This project was formerly known as "AWS ALB Ingress Controller"
- [How it works](https://kubernetes-sigs.github.io/aws-load-balancer-controller/v2.3/how-it-works/)
- Supports two traffic modes for ingress traffic - Instance mode, IP mode. By default, Instance mode is used, users can explicitly select the mode via `alb.ingress.kubernetes.io/target-type` annotation.
- Instance mode - Traffic is routed to k8s node through service's NodePort. Service referenced from ingress resources must be exposed by `type:NodePort` in order to be reached by the ALB.
- IP mode - Traffic is routed to pods directly. CNIs must support directly accessible POD ip via secondary IP address on ENI.

### Workloads on EKS cluster
- Deployment, ReplicaSet, StatefulSet, DaemonSet, Job
- coredns - A Deployment that deploys two replicas of `coredns` pods. Provides name resolution for all pods in the cluster. 
- aws-node - A DaemonSet that deploy one pod to each node in the cluster. These pods run Amazon VPC CNI controller. This workload is not deployed to Fargate nodes as Fargate nodes already have it.
- kube-proxy - A DaemonSet, enable networking communication among pods.

### Vertical Pod Autoscaler
Vertical Pod Autoscaler (VPA) frees the users from necessity of setting up-to-date resource limits and requests for the containers in their pods. When configured, it will set the requests automatically based on usage and thus allow proper scheduling onto nodes so that appropriate resource amount is available for each pod. It will also maintain ratios between limits and requests that were specified in initial containers configuration.

It can both down-scale pods that are over-requesting resources, and also up-scale pods that are under-requesting resources based on their usage over time.

Autoscaling is configured with a Custom Resource Definition object called VerticalPodAutoscaler. It allows to specify which pods should be vertically autoscaled as well as if/how the resource recommendations are applied.

### Horizontal Pod Autoscaler
The Kubernetes Horizontal Pod Autoscaler automatically scales the number of pods in a deployment, replication controller, or replica set based on that resource's CPU utilization. This can help your applications scale out to meet increased demand or scale in when resources are not needed, thus freeing up your nodes for other applications. When you set a target CPU utilization percentage, the Horizontal Pod Autoscaler scales your application in or out to try to meet that target.

The Horizontal Pod Autoscaler is a standard API resource in Kubernetes that simply requires that a metrics source (such as the Kubernetes metrics server) is installed on your Amazon EKS cluster to work. You do not need to deploy or install the Horizontal Pod Autoscaler on your cluster to begin scaling your applications. For more information, see Horizontal Pod Autoscaler
in the Kubernetes documentation.

## Networking
- VPCs and subnets must be tagged appropriately, so that Kubernetes knows that it can use them for deploying resources, such as load balancers.
- The nodes and control plane must be able to communicate over all ports through appropriately tagged security groups.
- You can implement a network segmentation and tenant isolation network policy. Network policies are similar to AWS security groups in that you can create network ingress and egress rules. Instead of assigning instances to a security group, you assign network policies to pods using pod selectors and labels. For more information, see Installing Calico on Amazon EKS.
- Fargate pods are deployed to private subnets only. Each pod is assigned a private IPv4 (and optionally, an IPv6) address from the CIDR block assigned to the subnet. Fargate does not support all pod networking options. 
- Amazon EKS recommends running a cluster in a VPC with public and private subnets so that Kubernetes can create public load balancers in the public subnets that load balance traffic to pods running on nodes that are in private subnets. You can run a cluster in a VPC with only private or only public subnets, depending on your networking and security requirements.
- When you create an Amazon EKS cluster, you specify the VPC subnets where Amazon EKS can place Elastic network interfaces. Amazon EKS requires subnets in at least two Availability Zone, and creates up to four network interfaces across these subnets to facilitate control plane communication to your nodes. The Amazon EKS created cluster security group and any additional security groups that you specify when you create your cluster are applied to these network interfaces. 
- Make sure that the subnets that you specify during cluster creation have enough available IP addresses for the Amazon EKS created network interfaces. If you're going to deploy a cluster that uses the IPv4 family, we recommend creating small (/28), dedicated subnets for Amazon EKS created network interfaces, and only specifying these subnets as part of cluster creation. Other resources, such as nodes and load balancers, should be launched in separate subnets from the subnets specified during cluster creation.
- If your Amazon VPC is running out of IPv4 addresses, you can associate a secondary CIDR to an existing VPC. With the new associated CIDR, you can create subnets using a subset of the newly associated CIDR. After creating the new subnet or subnets, you can create additional node groups, either managed or self-managed, that use the newly associated CIDR and subnets.
- Cluster Security Group - Amazon EKS clusters, starting with Kubernetes version 1.14 and platform version eks.3, create a cluster security group when they are created. This also happens when a cluster of an earlier version is upgraded to this Kubernetes version and platform version. A cluster security group is designed to allow all traffic from the control plane and managed node groups to flow freely between each other. By assigning the cluster security group to the elastic network interfaces created by Amazon EKS that allow the control plane to communicate with the managed node group instances, you don't need to configure complex security group rules to allow this communication. Any instance or network interface that is assigned this security group can freely communicate with other resources with this security group.
