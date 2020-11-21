
```
# Default Entrypoint 
/bin/sh -c

# Default Entrypoint + Command
sudo docker run -ti <image> <cmd>
# Docker executes
/bin/sh -c <cmd>

# Specified Entrypoint + Command
# Specify entrypoint using ENTRYPOINT directive in Dockerfile
# Specify entyrpoint using --entrypoint option to run
sudo docker run --entrypoint sh <image> <cmd> 

# Specify Dockerfile to build 
docker build -f <path-to-Dockerfile> -t <tag> .
```

|Docker|Kubernetes|Description|
|------|----------|-----------|
|entrypoint|cmd|Command array|
|cmd|args|Args array|
