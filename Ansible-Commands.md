# Pre requisities
- ansible.cfg
- hosts
- site.yml

|Description|Command|
|-----------|-------|
|Ping servers|`ansible <host-group-name> -m ping`|
|Check server uptime|`ansible <host-group-name> -m command -a uptime`|