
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

docker build -f <path-to-Dockerfile> -t <tag> .

