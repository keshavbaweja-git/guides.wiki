```
helm repo add <repo-url>
helm repo update
helm search repo <search-pattern>
helm search repo --versions <repo-name>/<chart-name>
helm pull <repo-name>/<chart-name> --version <version> --untar --untardir <untar-dir>

helm list -n <namespace>
helm uninstall <release-name> -n <namespace>


```