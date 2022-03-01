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

## AutoScaling
### Cluster Autoscaler 
Cluster Autoscaler automatically adjusts the number of nodes in your cluster when pods fail or are rescheduled onto other nodes. The Cluster Autoscaler is typically installed as a Deployment in your cluster. It uses leader election to ensure high availability, but scaling is done by only one replica at a time.

Kubernetes Cluster Autoscaler is a core component of the Kubernetes control plane that makes scheduling and scaling decisions.  Cluster Autoscaler on AWS is an implementation of Kubernetes Cluster Autoscaler that communicates with AWS services like Amazon EC2. 

Node group is an abstraction for a group of nodes used in Cluster Autoscaler and Cluster API. Nodes in a node group share several common properties like labels and taints. They can consists of nodes in more than one AZ or different instance types.

Amazon EC2 Auto Scaling groups are configured to launch instances that automatically join their Kubernetes cluster. They also apply labels and taints to their corresponding node resource in the Kubernetes API.

Managed node groups are managed using Amazon EC2 Auto Scaling groups, and are compatible with the Cluster Autoscaler.

### Karpenter
Karpenter works in tandem with the Kubernetes scheduler by observing incoming pods over the lifetime of the cluster. It launches or terminates nodes to maximize application availability and cluster utilization. When there is enough capacity in the cluster, the Kubernetes scheduler will place incoming pods as usual. When pods are launched that cannot be scheduled using the existing capacity of the cluster, Karpenter bypasses the Kubernetes scheduler and works directly with your provider’s compute service, (for example, Amazon EC2), to launch the minimal compute resources needed to fit those pods and binds the pods to the nodes provisioned. As pods are removed or rescheduled to other nodes, Karpenter looks for opportunities to terminate under-utilized nodes. Running fewer, larger nodes in your cluster reduces overhead from daemonsets and Kubernetes system components and provides more opportunities for efficient bin-packing.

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
- Private subnets must have access to required AWS services, like ECR to pull container images.
- Public subnets must be configured to auto-assign IPv4 or IPV6 addresses
- You can implement a network segmentation and tenant isolation network policy. Network policies are similar to AWS security groups in that you can create network ingress and egress rules. Instead of assigning instances to a security group, you assign network policies to pods using pod selectors and labels. For more information, see Installing Calico on Amazon EKS.

- EKS control plane is deployed in a EKS managed VPC. EKS creates and manages ENIs in customer VPC that allow data plane components and workloads deployed on EC2 or Fargate to communicate with control plane.

- Each worker node is assigned a private IP address from the CIDR range of the subnet it is deployed in. Multiple ENIs can be associated with a worker node and each ENI can have multiple IP addresses associated with it. `aws-node` in the AWS implementation of CNI and provides native VPC routing for pods. `aws-node` is deployed on each worker node.

- By default, the source IPv4 address of each pod that communicates with resources outside of the VPC is translated through network address translation (NAT) to the primary IP address of the primary network interface attached to the node. You can change this behavior to instead have a NAT device in a private subnet translate each pod's IPv4 address to the NAT device's IPv4 address.

- Fargate pods are deployed to private subnets only. Each pod is assigned a private IPv4 (and optionally, an IPv6) address from the CIDR block assigned to the subnet. Fargate does not support all pod networking options. 

- Amazon EKS recommends running a cluster in a VPC with public and private subnets so that Kubernetes can create public load balancers in the public subnets that load balance traffic to pods running on nodes that are in private subnets. You can run a cluster in a VPC with only private or only public subnets, depending on your networking and security requirements.

- When you create an Amazon EKS cluster, you specify the VPC subnets where Amazon EKS can place Elastic network interfaces. Amazon EKS requires subnets in at least two Availability Zone, and creates up to four network interfaces across these subnets to facilitate control plane communication to your nodes. The Amazon EKS created cluster security group and any additional security groups that you specify when you create your cluster are applied to these network interfaces. 

- Make sure that the subnets that you specify during cluster creation have enough available IP addresses for the Amazon EKS created network interfaces. If you're going to deploy a cluster that uses the IPv4 family, we recommend creating small (/28), dedicated subnets for Amazon EKS created network interfaces, and only specifying these subnets as part of cluster creation. Other resources, such as nodes and load balancers, should be launched in separate subnets from the subnets specified during cluster creation.

- If your Amazon VPC is running out of IPv4 addresses, you can associate a secondary CIDR to an existing VPC. With the new associated CIDR, you can create subnets using a subset of the newly associated CIDR. After creating the new subnet or subnets, you can create additional node groups, either managed or self-managed, that use the newly associated CIDR and subnets.

- Cluster Security Group - Amazon EKS clusters, starting with Kubernetes version 1.14 and platform version eks.3, create a cluster security group when they are created. This also happens when a cluster of an earlier version is upgraded to this Kubernetes version and platform version. A cluster security group is designed to allow all traffic from the control plane and managed node groups to flow freely between each other. By assigning the cluster security group to the elastic network interfaces created by Amazon EKS that allow the control plane to communicate with the managed node group instances, you don't need to configure complex security group rules to allow this communication. Any instance or network interface that is assigned this security group can freely communicate with other resources with this security group.

### CNI
- Amazon EKS supports native VPC networking with the Amazon VPC Container Network Interface (CNI) plugin for Kubernetes. This plugin assigns a private IPv4 or IPv6 address from your VPC to each pod. The plugin is an open-source project that is maintained on GitHub. The Amazon VPC CNI plugin is fully supported for use on Amazon EKS and self-managed Kubernetes clusters on AWS.
- Kubernetes can use the Container Networking Interface (CNI) for configurable networking setups. The Amazon VPC CNI plugin might not meet requirements for all use cases. Amazon EKS maintains a network of partners that offer alternative CNI solutions with commercial support options. 

- When you create an Amazon EKS node, it has one network interface. All Amazon EC2 instance types support more than one network interface. The network interface attached to the instance when the instance is created is called the primary network interface. Any additional network interface attached to the instance is called a secondary network interface. Each network interface can be assigned multiple private IP addresses. One of the private IP addresses is the primary IP address, whereas all other addresses assigned to the network interface are secondary IP addresses.

- [How many network interfaces and private IP addresses are supported for each network interface](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html#AvailableIpPerENI). For example, an m5.large instance type supports three network interfaces and ten private IP addresses for each network interface. 

- The Amazon VPC Container Network Interface (CNI) plugin for Kubernetes is deployed with each of your Amazon EC2 nodes in a Daemonset with the name aws-node. The plugin consists of two primary components - L-IPAM daemon, CNI plugin

- L-IPAM daemon – Responsible for creating network interfaces and attaching the network interfaces to Amazon EC2 instances, assigning secondary IP addresses to network interfaces, and maintaining a warm pool of IP addresses on each node for assignment to Kubernetes pods when they are scheduled. When the number of pods running on the node exceeds the number of addresses that can be assigned to a single network interface, the plugin starts allocating a new network interface, as long as the maximum number of network interfaces for the instance aren't already attached. There are configuration variables that allow you to change the default value for when the plugin creates new network interfaces. See see [WARM_ENI_TARGET, WARM_IP_TARGET and MINIMUM_IP_TARGET](https://github.com/aws/amazon-vpc-cni-k8s/blob/master/docs/eni-and-ip-target.md)

- How many pods can be deployed to a node?
```
(Number of network interfaces for the instance type × (the number of IP addressess per network interface - 1)) + 2
```
Using this formula, an m5.large instance type can support a maximum of 29 pods. System pods count towards the maximum pods. For example, the CNI plugin and kube-proxy pods run on every node in a cluster, so you're only able to deploy 27 additional pods to an m5.large instance, not 29. Further, CoreDNS runs on some of the nodes in the cluster, which decrements the maximum pods by another one for the nodes it runs on.

- By default, all pods deployed to a node are assigned the same security groups and are assigned private IP addresses from a CIDR block that is assigned to the subnet that one of the instance's network interfaces is connected to.

- CNI plugin – Responsible for wiring the host network (for example, configuring the network interfaces and virtual Ethernet pairs) and adding the correct network interface to the pod namespace.

- Amazon VPC CNI plugin requires IAM permissions. Creates and is configured to use a service account named aws-node when it's deployed. The service account is bound to a Kubernetes `clusterrole` named aws-node, which is assigned the required Kubernetes permissions. 

- Use eksctl CLI to create a k8s serviceaccount, IAM role with `AmazonEKS_CNI_Policy` and annotate the serviceaccount with the created IAM role. aws-node DS is then patched to use this serviceaccount. Once this has been done, `AmazonEKS_CNI_Policy` can be removed from worker node Instance role.

### Increase available IP addresses
- You can configure version 1.9.0 or later of the Amazon VPC CNI add-on to assign /28 IPv4 address prefixes. Without enabling this capability, the add-on must make more Amazon EC2 API calls to configure the network interfaces and IP addresses necessary for pod connectivity. The frequency of these API calls combined with a high number of network interfaces in each VPC can lead to longer pod and instance launch times as clusters grow to larger sizes. This results in scaling delays to meet the demand of large and spiky workloads, and adds cost and management overhead because you need to provision additional clusters and VPCs to meet scaling requirements.

### External SNAT
- Communication within a VPC (such as pod to pod) is direct between private IP addresses and requires no source network address translation (SNAT). When IP traffic is destined for an IPv4 address outside of the VPC, the Amazon VPC CNI plugin for Kubernetes translates the private IP address of each pod to the primary private IP address assigned to the primary elastic network interface of the Amazon EC2 node that the pod is running on, by default. 

- SNAT Enables pods to communicate bi-directionally with the internet. The node must be in a public subnet and have a public or Elastic IP address assigned to the primary private IP address of its primary network interface. The traffic is translated to and from the public or Elastic IP address and routed to and from the internet by an internet gateway. SNAT is necessary because the internet gateway can only translate between the primary private and public or Elastic IP address assigned to the primary network interface of the Amazon EC2 instance node that pods are running on.

- If your Pods with private IP address need to communicate with other private IP address spaces (for example, Direct Connect, VPC Peering or Transit VPC), then you need to enable external SNAT, i.e. disable SNAT in the CNI

### IAM authentication
- Securely authenticate users via well-known IAM methods
- Map users and roles to users within the cluster
- Centrally manage Kubernetes RBAC along with IAM permissions

### Calico
- Kubernetes network policies are implemented by network plugins rather than Kubernetes itself. Simply creating a network policy resource without a network plugin to implement it, will have no effect on network traffic.

- The Calico plugin implements the full set of Kubernetes network policy features. In addition, Calico supports Calico network policies, providing additional features and capabilities beyond Kubernetes network policies. Kubernetes and Calico network policies work together seamlessly, so you can choose whichever is right for you, and mix and match as desired.

- How Kubernetes assigns IP address to pods is determined by the IPAM (IP Address Management) plugin being used. The AWS IPAM plugin dynamically allocates small blocks of IP addresses to nodes as required, using IP addresses from the underlying VPC (Virtual Private Cloud). The AWS IPAM plugin is used in conjunction with the Amazon VPC CNI plugin to provide VPC native pod networking.

- The CNI (Container Network Interface) plugin being used by Kubernetes determines the details of exactly how pods are connected to the underlying network.

- The AWS Amazon VPC CNI and IPAM plugins provide pods with IP addresses from the underlying VPC (Virtual Private Cloud) to provide a VPC-Native pod network. The AWS VPC is used to route pod traffic between nodes, and understands which pod IP address are located on which nodes. This avoids the need for an overlay, and typically has good network performance characteristics.

- In addition, pod IPs are understood by the broader AWS network, so for example, VMs outside of the cluster can connect directly to any pod without going via a Kubernetes service if desired.

- No overlay - Operating without using an overlay provides the highest performance network. The packets that leave your pods are the packets that go on the wire. For completeness, in contrast, with an overlay network, packets between pods on different nodes are encapsulated using a protocol such as VXLAN or IPIP, wrapping each original packet in an outer packet that uses node IPs, and hiding the pod IPs of the inner packet. This can be done very efficiently by the Linux kernel, but it still represents a small overhead, which you might want to avoid if running particularly network intensive workloads.

Calico stores the operational and configuration state of your cluster in a central datastore. If the datastore is unavailable, your Calico network continues operating, but cannot be updated (no new pods can be networked, no policy changes can be applied, etc.). Calico has two datastore drivers you can choose from
- etcd - for direct connection to an etcd cluster
- Kubernetes - for connection to a Kubernetes API server

The advantages of using Kubernetes as the datastore are:
- It doesn’t require an extra datastore, so is simpler to install and manage
- You can use Kubernetes RBAC to control access to Calico resources
- You can use Kubernetes audit logging to generate audit logs of changes to Calico resources

For completeness, the advantages of using etcd as the datastore are:
- Allows you to run Calico on non-Kubernetes platforms (e.g. OpenStack)
- Allows separation of concerns between Kubernetes and Calico resources, for example allowing you to scale the datastores independently
- Allows you to run a Calico cluster that contains more than just a single Kubernetes cluster, for example, bare metal servers with Calico host protection inter networking with a Kubernetes cluster or multiple Kubernetes clusters.


### Why Amazon VPC CNI plugin
1. Supports custom networking where in pods can be scheduled in different subnets(with different CIDR ranges) than the ones that were used in cluster creation.
2. Amazon EKS only officially supports Amazon VPC CNI plugin. Amazon EKS runs upstream K8s and is certified K8s conformant, so alternate CNI plugins like Calico, Cilium, Weave Net can be used with EKS. However Amazon recommends to have enterprise support available for these products from respective vendors.
3. No performance overhead associated with an overlay network, where in there is a performance cost associated with wrapping/unwrapping of original IP packet from the pod.
4. Implements simple networking model, where in pods are assigned IP addresses from a flat IP address space of VPC. This makes it easier to troubleshoot issues. 

### Networking best practices
1. If you have pods deployed in private subnets, consider deploying NAT Gateway in each AZ for a zone independent architecture.
2. Size the subnets you will use for pod networking for future growth. /16 network has 65534 usable IP addresses, which are divided into eight subnets (3 AZS) (1 public + 1 private / AZ) (Two reserved) with 8190 addresses,
3. CNI metrics helper is a tool that you can use to scrape network interface and IP address information, aggregate metrics at the cluster level, and publish the metrics to Amazon CloudWatch. Metrics reported - no. network interfaces supported, allocated, no. of IP addresses avaiblable, allocated. Track and troubleshoot issues.
4. If pods with private IP addresses need to communicate with other private IP address spaces (S2S VPN, Direct Connect, VPC Peering, Transit Gateway) then you need to enable external SNAT.
5. When CNI custom networking is enabled, worker nodes primary network interface is not used for pod placement. You will need to create an ENIconfig custom resource for each subnet you want to use for Pod networking. - The securityGroups field should have the ID of the security group attached to the worker nodes. The name field should be the name of the Availability Zone in your VPC.
6. CoreDNS fulfills name resolution and service discovery functions in Kubernetes. It is installed by default on EKS clusters. For interoperability, the Kubernetes Service for CoreDNS is still named kube-dns. CoreDNS Pods run as part of a Deployment in kube-system namespace, and in EKS, by default, it runs two replicas with declared requests and limits. DNS queries are sent to the kube-dns Service that runs in the kube-system Namespace.
7. Monitor CoreDNS metrics - latency, error, memory consumption which are exported in Prometheus format. 
8. You can improve the Cluster DNS performance by running NodeLocal DNSCache. This feature runs a DNS caching agent on cluster nodes as a DaemonSet. All the pods use the DNS caching agent running on the node for name resolution instead of using kube-dns Service. 
9. Another method of improving Cluster DNS performance is by automatically horizontally scaling the CoreDNS Deployment based on the number of nodes and CPU cores in the cluster. Horizontal cluster-proportional-autoscaler is a container that resizes the number of replicas of a Deployment based on the size of the schedulable data-plane. 


### Why AWS Load Balancer Controller
1. Ingress groups annotation allows multiple ingress resources to be grouped together. The controller merges ingress rules from all ingresses within an ingress group and supports them with a single ALB. Consideration - all users of ingress groups must be within the same trust boundary, there is a risk that an ingress rule may be overwritten by a new rule in the same ingress group.
2. SSL Redirect - every HTTP listener is configured with a default action which redirects to HTTPS port, other rules are ignored.
3. Target type of `ip` where traffic is routed directly to pods allows stick sessions on the ALB.
4. Build sophisticated routing rules using `actions` and `conditions` annotations. E.g. use actions to route incoming request across tow services. Use conditions to specify routing conditions bases of http header, request method, query string, source ip in addition to host and path based routing available in Ingress spec.
5. Access control - `alb.ingress.kubernetes.io/inbound-cidrs`
6. Authentication - ALB provisioned can be integrated with OIDC or Cognito.
7. SSL Certificate - `alb.ingress.kubernetes.io/certificate-arn`, if certificate arn has not been specified, it will be discovered based on 
`spec.tls.hosts` or `rules.host`


### Cluster Autoscaler best practices
1. Keep version of Cluster Autoscaler(CA) same as version of the cluster.
2. Enable Auto Discovery, allowing CA to automatically discover node groups to manage based on tags
3. Each node in a node group has identical scheduling properties - labels, taints and resources.
4. For ASGs configured with MixedInstancePolicies, selected instance types should have same shape for CPU, Memory and GPU.
5. First instance type specified in MixedInstancePolicy is used to simulate scheduling. With different instance types it is possible to have resource wastage or pod scheduling failures.
6. Fewer node groups with higher number of nodes are preferred.
7. Tune scalability/performance of CA - resources allocated, scan interval, no. of node groups. CA loads entire cluster state into memory - pods, nodes and node groups. Default scan interval is 10 secs, this can be reduced to 1min and launching a node on EC2 can take 1min or more.
8. VPA or Addon Resizer can be used to scale CA.
9. Reducing the no. of nodes groups - use namespaces with ResourceQuotas to isolate pods, Pods should have Resource Requests and Limits specified, larger node types result in more efficient bin packing, NodeTaints and NodeSelectors should be used as an exception.
10. For a very large no. of node groups, it is possible to set up multiple instances of CA, each configured to manage a subset of node groups. Mutliple instances of CAs don;t communicate, it is possible for multiple CAs to action a scale out event.
11. `--expander=priority` enables your cluster to prioritize a node group / ASG, and if it is unable to scale for any reason, it will choose the next node group in the prioritized list. 
12. To avoid deployment latency, Overprovisioning is implemented using temporary pods with negative priority, which occupy space in the cluster. When newly created pods are unschedulable and have higher priority, the temporary pods will be preempted to make room. The temporary pods then become unschedulable, triggering the Cluster Autoscaler to scale out new overprovisioned nodes.

### EKS Security best practices - Runtime
1. Consider dropping Linux capabilities before writing seccomp/AppArmor profiles.
2. seccomp is a Linux kernel native feature to control access to system calls. `strace` - identify syscalls your application is making, `syscall2seccomp` - create a seccomp profile from strace output. Docker has a default seccomp profile
3. AppArmor is like seccomp, in addition also restricts filesystem access of the container. It is only available on Ubuntu/Debian distributions
4. Use 3rd party solution


### Load balancers
AWS allows you to terminate TLS at any of the load balancer types available. L7 load balancers are required to terminate TLS so they can read information from the request. L4 load balancers are able to perform SSL passthrough, which allows your ingress controller to terminate TLS. L7 load balancers can inform your ingress controller of whether the request originated encrypted by setting X-Forwarded-Proto whereas L4 load balancers cannot.

If you are terminating TLS at the load balancer, you can use Amazon Certificate Manager (ACM) to manage your TLS certificates. If you are terminating TLS at your ingress controller, then your ingress controller is responsible for how it manages TLS certificates. If you chose to terminate TLS at your ingress controller or at an L7 load balancer, your ingress controller will be able to identify if the request arrived over an encrypted connection or not, and fully manage if you want to allow, deny, or automatically redirect cleartext traffic to an encrypted connection.

L7 load balancers preserve client IP this information by appending to the `X-Forwarded-For` header. This passes the IP address of your client to your ingress controller and upstream services. L4 load balancers cannot preserve this information in the same way. Instead, the ability to do this requires some tradeoffs.