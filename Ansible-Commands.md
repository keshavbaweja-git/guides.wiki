# Pre requisities
- ansible.cfg
```
[defaults]
inventory = hosts
remote_user = <remote-username>
private_key_file = <path-to-private-key>
```
- hosts
- site.yml

|Description|Command|
|-----------|-------|
|Ping servers|`ansible <host-group-name> -m ping`|
|Check server uptime|`ansible <host-group-name> -m command -a uptime`|
|Pass command line args to playbook|`ansible-playbook <pb.yml> --extra-vars "arg1=value1 arg2=value2"`|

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

### Create symbolic link
```
  - name: Create "current" symbolic link
    file:
      src: "<path_to>"
      path: "<symbolic_link>"
      state: link
```


### Display current host name
```
    debug:
      msg: "{{ansible_fqdn}}"
```
