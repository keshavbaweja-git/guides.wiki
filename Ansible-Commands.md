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
To avoid overwrites on reruns, add a parameter "creates" with value set to path of one of the file created by unarchive action. If that file exists, unarchive won't overwrite.
 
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
