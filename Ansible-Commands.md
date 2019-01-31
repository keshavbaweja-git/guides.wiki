# Pre requisities
- ansible.cfg
- hosts
- site.yml

|Description|Command|
|-----------|-------|
|Ping servers|`ansible <host-group-name> -m ping`|
|Check server uptime|`ansible <host-group-name> -m command -a uptime`|

### Unarchive
```
  - name: Copy and unarchive installation
    unarchive:
      src: "{{ installation_file }}"
      dest: "{{ destination_folder}}"
```

### Create directory
```
    file:
      path: "{{ destination_folder }}"
      state: "directory"

```
### Display current host name
```
    debug:
      msg: "{{ansible_fqdn}}"

```
