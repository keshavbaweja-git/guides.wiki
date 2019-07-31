### Cluster
|Description|Command|
|-----------|-------|
|View cluster info|`kubectl cluster info`|
|View nodes in cluster|`kubectl get nodes`|


### Context
|Description|Command|
|-----------|-------|
|View current context|`kubectl config current-context`|
|Use a context|`kubectl config use <context-name>`|

A Context comprises 
- Cluster
- Namespace
- User

### List Resources
|Description|Command|
|-----------|-------|
|View pods|`kubectl get pods`|
|View pod|`kubectl get pod <pod-name>`|
|Describe pod|`kubectl describe pod <pod-name>`|
|View deployments|`kubectl get deployments`|
|View deployment|`kubectl get deployment <deployment-name>`|
|Describe deployment|`kubectl describe deployment <deployment-name>`|

### Pod management
|Description|Command|
|-----------|-------|
|View logs|`kubectl logs <pod-name>`|
|List environment variables in a pod with one container|`kubectl exec <pod-name> env`|
|Start bash session inside a single container in a pod|`kubectl exec -ti <pod-name> bash`|
|Force delete a pod|`kubectl delete pods <pod_name> --grace-period=0 --force -n <namespace>`|
|List all container images in a pod|[List all container images in a pod](https://kubernetes.io/docs/tasks/access-application-cluster/list-all-running-container-images/)|

### Resource management
|Description|Command|
|-----------|-------|
|Create resources described in manifest file/folder|`kubectl apply -f <folder> --recursive`|
|Delete resources described in manifest file/files in a folder|`kubectl delete -f <folder> --recursive`|
|Export a Deployment as yaml|`kubectl get deployment <deployment_name> -o yaml --export`|
|Scale a replica-set|`kubectl scale rs <rs-name> --replicas=5`|
|Delete all resources in a namespace|`kubectl delete all --all -n <namespace>`|

### Create resources imperatively
```
# Create a Deployment
kubectl run <deployment-name> \ 
--image=<image-name> \
--replicas=3 \
--labels app=frontend \ 
--expose \
--port=<port-number> 

# Create a Pod
kubectl run <pod-name> \
--generator=run-pod/v1 \ 
--image=<image-name> \
--replicas=3 \
--labels app=frontend \
--expose \
--port=<port-number>  

# Create a Replica Set
kubectl run <rs-name> \ 
--generator=run/v1 \
--image=<image-name> \
--replicas=3 \
--labels app=frontend \ 
--expose \
--port=<port-number> 

# Create a Service
kubectl expose pod \
<pod-name> \
--name <service-name> \
--port <container-port> \
--dry-run
-o yaml

kubectl expose pod \
redis \
--name redis-service \
--port=6379 \
--dry-run \ 
-o yaml

kubectl create service \
<service-type> \ 
// clusterip, nodeport, loadbalancer, externalname
<service-name> \
--tcp <service-port:container-port> \
--dry-run \
-o yaml 

kubectl create service \ 
clusterip \ 
my-clusterip-service \
--tcp=6379:6379 \
--dry-run \
-o yaml
```
### Rollout
```
# Rollout history
kubectl rollout history \
deployment <deployment-name>

# Rollout status
kubectl rollout status \
deployment <deployment-name>

# Rollout undo
kubectl rollout undo \
deployment <deployment-name>
```
### Set image
```
kubectl set image \
deployment <deployment-name> \
<container-name>=<image-name>
```
### Export Pod Name
```
export POD_NAME=$(kubectl get pods -o go-template --template '{{range .items}}{{.metadata.name}}{{"\n"}}{{end}}')
echo Name of the Pod: $POD_NAME
```

### Pod API
```
curl http://localhost:8001/api/v1/namespaces/default/pods/$POD_NAME/proxy/
```

### Concepts
- Pods are fungible resources.
- Each Pod gets an IP address, however applications can't rely on this IP address for routing. This IP address changes with Pod restarts.
- A Service is an abstraction that defines a logical set of Pods and  a policy by which to access them.
- Set of Pods targeted by a Service is determined by a "Selector" defined in Service spec.
- Every node in a Kubernetes cluster runs a kube-proxy. A kube-proxy is responsible for implementing a form of Virtual IP for services of type other than ExternalName.
- Why Kubernetes cluster does not use round robin DNS routing?
  - DNS implementations have a history of not respecting TTL on DNS records.
  - Applications can look up DNS records initially and cache them for all subsequent requests.
  - Low or zero TTL on DNS records could impose high load on DNS server, impacting performance.
- When a Pod is run on a node, the kubelet adds a set of environment variables for each active Service.

### Components
#### kube-apiserver
- Provides a REST API, coordintates cluster management
#### ETCD Cluster
- Distributed Key-Value store
- Cluster information
#### kube-scheduler
- Identifies the node for pod placement
#### Controller Manager
- Node Controller
- Replication Controller
#### Container Runtime Environment (Docker, ContainerD)
#### kubelet
- Agent that run on each worker node
#### kube-proxy
- Configures routing on nodes leveraging IP Tables.