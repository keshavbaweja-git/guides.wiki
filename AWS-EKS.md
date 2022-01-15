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
