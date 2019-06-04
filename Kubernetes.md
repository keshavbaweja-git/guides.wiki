|Description|Command|
|-----------|-------|
|View current context|`kubectl config current-context`|
|Use a context|`kubectl config use <context-name>`|
|View cluster info|`kubectl cluster info`|
|View nodes in cluster|`kubectl get nodes`|
|Launch an app|`kubectl run <app_name> \`  <br> `--image=<image_name> \` <br> `--port=<port_number> \`|
|List deployments|`kubectl get deployments`|
|List pods|`kubectl get pods`|
|Describe pods|`kubectl describe pods`|
|View logs|`kubectl logs $POD_NAME`|
|List environment variables in pod with one container|`kubectl exec $POD_NAME env`|
|Start bash session inside a single container in a pod|`kubectl exec -ti $POD_NAME bash`|
|Export deployment yaml from server|`kubectl get deployment <deployment_name> -o yaml --export`|
|Apply all manifests under a folder to cluster|`kubectl apply -f <folder>`|
|Delete all manifests under a folder from cluster|`kubectl delete -f <folder>`|



### Export Pod Name
```
export POD_NAME=$(kubectl get pods -o go-template --template '{{range .items}}{{.metadata.name}}{{"\n"}}{{end}}')
echo Name of the Pod: $POD_NAME
```

### Pod API
```
curl http://localhost:8001/api/v1/namespaces/default/pods/$POD_NAME/proxy/
```

