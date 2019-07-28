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

### List Resources
|Description|Command|
|-----------|-------|
|View pods|`kubectl get pods`|
|View pod|`kubectl get pod <pod-name>`|
|Describe pod|`kubectl describe pod <pod-name>`|
|View deployments|`kubectl get deployments`|
|View deployment|`kubectl get deployment <deployment-name>`|
|Describe deployment|`kubectl describe deployment <deployment-name>`|

|Description|Command|
|-----------|-------|
|Launch an app|`kubectl run <app_name> \`  <br> `--image=<image_name> \` <br> `--port=<port_number> \`|
|View logs|`kubectl logs $POD_NAME`|
|List environment variables in pod with one container|`kubectl exec $POD_NAME env`|
|Start bash session inside a single container in a pod|`kubectl exec -ti $POD_NAME bash`|
|Export deployment yaml from server|`kubectl get deployment <deployment_name> -o yaml --export`|
|Apply all manifests under a folder to cluster|`kubectl apply -f <folder>`|
|Delete all manifests under a folder from cluster|`kubectl delete -f <folder>`|
|List all container images in a pod|[List all container images in a pod](https://kubernetes.io/docs/tasks/access-application-cluster/list-all-running-container-images/)|
|Force delete a pod|`kubectl delete pods <pod_name> --grace-period=0 --force -n <namespace>`|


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