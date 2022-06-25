# Ansible Beginner


## Ansible essentials

- Ansible works with SSH for Linux Hosts or Windows Poershell remoting for Windows
- Ansible is agentless
- Uses `/etc/ansible/hosts` as default inventory file
- 

 
## How to install Ansible

```
[root@ansible-controller ~]# dnf install ansible
```


## Sample Inventory File

This is an example of Inventory file with Linux/SSH and Windows connection, using user and password

```
web1 ansible_host=server1.company.com ansible_connection=ssh ansible_user=root ansible_ssh_pass=Password123!
web2 ansible_host=server2.company.com ansible_connection=ssh ansible_user=root ansible_ssh_pass=Password123!
web3 ansible_host=server3.company.com ansible_connection=ssh ansible_user=root ansible_ssh_pass=Password123!
db1 ansible_host=server4.company.com ansible_connection=winrm ansible_user=administrator ansible_password=Password123!
```


## Sample of Inventory file with group and parent group

```
sql_db1 ansible_host=sql01.xyz.com ansible_connection=ssh ansible_user=root ansible_ssh_pass=Lin$Pass
sql_db2 ansible_host=sql02.xyz.com ansible_connection=ssh ansible_user=root ansible_ssh_pass=Lin$Pass
web_node1 ansible_host=web01.xyz.com ansible_connection=winrm ansible_user=administrator ansible_password=Win$Pass
web_node2 ansible_host=web02.xyz.com ansible_connection=winrm ansible_user=administrator ansible_password=Win$Pass
web_node3 ansible_host=web03.xyz.com ansible_connection=winrm ansible_user=administrator ansible_password=Win$Pass

[db_nodes]
sql_db1
sql_db2

[web_nodes]
web_node1
web_node2
web_node3

[boston_nodes]
sql_db1
web_node1

[dallas_nodes]
sql_db2
web_node2
web_node3

[us_nodes:children]
boston_nodes
dallas_nodes
```

## Some more Inventory parameters:

```
- ansible_connection - ssh/winrm/localhost
- ansible_port - 22/5986
- ansible_user - root/administrator
- ansible_ssh_pass - Password
```

## Example creating new group all_servers

```
# Sample Inventory File

# Web Servers
web1 ansible_host=server1.company.com ansible_connection=ssh ansible_user=root ansible_ssh_pass=Password123!
web2 ansible_host=server2.company.com ansible_connection=ssh ansible_user=root ansible_ssh_pass=Password123!
web3 ansible_host=server3.company.com ansible_connection=ssh ansible_user=root ansible_ssh_pass=Password123!

# Database Servers
db1 ansible_host=server4.company.com ansible_connection=winrm ansible_user=administrator ansible_password=Password123!


[web_servers]
web1
web2
web3

[db_servers]
db1

[all_servers:children]
web_servers
db_servers
```


# Working with Modules

## Ansible Modules for scripts

```
-
    name: 'Execute a script on all web server servers'
    hosts: web_servers
    tasks:
        -
            name: 'Execute a script on all web server servers'
            script: /tmp/install_script.sh
```


## Ansible module for Services
```
-
    name: 'Execute a script on all web server servers'
    hosts: web_nodes
    tasks:
        -
            name: 'Execute a script'
            script: /tmp/install_script.sh
        -
            name: 'Start httpd service'
            service: 'name=httpd state=started'
```

Another way to work with Service

```
        -
            name: 'Start httpd service'
            service: 
                name: httpd 
                state: started
```

## Ansible modules with Lineinfile - how to add a line in specific file

```
-
    name: 'Execute a script on all web server nodes and start httpd service'
    hosts: web_nodes
    tasks:
        -
            name: 'Update entry into /etc/resolv.conf'
            lineinfile:
                path: /etc/resolv.conf
                line: 'nameserver 10.1.250.10'
        -
            name: 'Execute a script'
            script: /tmp/install_script.sh
        -
            name: 'Start httpd service'
            service:
                name: httpd
                state: present

```

## Ansible module to add new user

```
-
    name: 'Create new user'
    hosts: web_nodes
    tasks:
        -
            name: 'Create a new user'
            user:
                name: web_user
                uid: 1040
                group: developers

```


# Ansible Variables

## Adding a variable into inventory file

```
# Sample Inventory File

localhost ansible_connection=localhost nameserver_ip=10.1.250.10
```


## Using variables in the playbook called nameserver_ip

```
-
    name: 'Update nameserver entry into resolv.conf file on localhost'
    hosts: localhost
    tasks:
        -
            name: 'Update nameserver entry into resolv.conf file'
            lineinfile:
                path: /etc/resolv.conf
                line: 'nameserver {{ nameserver_ip }}'

```


## Using variables with firewall snmp port 

### Inventory file

```
# Sample Inventory File

localhost ansible_connection=localhost nameserver_ip=10.1.250.10 snmp_port=160-161
```

### Using variable with firewall snmp port

```
        -
            name: 'Disable SNMP Port'
            firewalld:
                port: '{{ snmp_port }}' 
                permanent: true
                state: disabled
``` 


## Using variables set at the play level and using it at the task level

```-
    name: 'Update nameserver entry into resolv.conf file on localhost'
    hosts: localhost
    vars:
        car_model: 'BMW M3'
        country_name: 'USA'
        title: 'Systems Engineer'
    tasks:
        -
            name: 'Print my car model'
            command: 'echo "My car''s model is {{ car_model }}"'
        -
            name: 'Print my country'
            command: 'echo "I live in the {{ country_name }}"'
        -
            name: 'Print my title'
            command: 'echo "I work as a {{ title }}"'
```

