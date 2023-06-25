# Ansible Beginner


## Ansible essentials

- Ansible works with SSH for Linux Hosts or Windows Poershell remoting for Windows
- Ansible is agentless
- Uses `/etc/ansible/hosts` as default inventory file
- 

 
## How to install Ansible


See the example when we don't have ansible installed 

```
[root@vsi-andre-rocky-eu-de ~]$ ansible
-bash: ansible: command not found
```

We can first install epel-release repo 

```
[root@vsi-andre-rocky-eu-de ~]$ dnf install epel-release
Last metadata expiration check: 1:17:35 ago on Fri 16 Jun 2023 11:50:27 UTC.
Dependencies resolved.
==================================================================================================================================================================
 Package                                   Architecture                        Version                                  Repository                           Size
==================================================================================================================================================================
Installing:
 epel-release                              noarch                              8-18.el8                                 extras                               24 k
...

Installed:
  epel-release-8-18.el8.noarch

Complete!
```

Now we can install Ansible

```
[root@ansible-controller ~]# dnf install ansible
```


## Creating a ssh key 

```
[cloud_user@da503752af1c ~]$ ssh-keygen 
Generating public/private rsa key pair.
Enter file in which to save the key (/home/cloud_user/.ssh/id_rsa): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/cloud_user/.ssh/id_rsa.
Your public key has been saved in /home/cloud_user/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:c+MN4enFunJeOmFo7dUqesxugxfMLFFTVCYaD3wcdOs cloud_user@da503752af1c.mylabserver.com
The key's randomart image is:
+---[RSA 3072]----+
|         .o=*o+  |
|          +=o+ . |
|         .oo. .  |
|        .. + .   |
|        SB* o.E  |
|        +=O*. .  |
|       . B++o.   |
|        o %+.    |
|        .X=+     |
+----[SHA256]-----+
```

## Sending ssh key to localhost


```
[cloud_user@da503752af1c ~]$ ssh-copy-id cloud_user@localhost
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/cloud_user/.ssh/id_rsa.pub"
The authenticity of host 'localhost (::1)' can't be established.
ECDSA key fingerprint is SHA256:tlHLk4erKleFWTPy92Dff+4rnQRN1ewpNfekEcweVy4.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
Password: 

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'cloud_user@localhost'"
and check to make sure that only the key(s) you wanted were added.
```

### Editing /etc/ansible/hosts

```
[cloud_user@da503752af1c ~]$ ansible all --list-hosts
  hosts (1):
    127.0.0.1
[cloud_user@da503752af1c ~]$ cat /etc/ansible/hosts
# This is the default ansible 'hosts' file.
#
# It should live in /etc/ansible/hosts
#
#   - Comments begin with the '#' character
#   - Blank lines are ignored
#   - Groups of hosts are delimited by [header] elements
#   - You can enter hostnames or ip addresses
#   - A hostname/ip can be a member of multiple groups

# Ex 1: Ungrouped hosts, specify before any group headers:
127.0.0.1
## green.example.com
## blue.example.com
## 192.168.100.1
## 192.168.100.10

# Ex 2: A collection of hosts belonging to the 'webservers' group:

## [webservers]
## alpha.example.org
## beta.example.org
## 192.168.1.100
## 192.168.1.110

# If you have multiple hosts following a pattern, you can specify
# them like this:

## www[001:006].example.com

# Ex 3: A collection of database servers in the 'dbservers' group:

## [dbservers]
##
## db01.intranet.mydomain.net
## db02.intranet.mydomain.net
## 10.25.1.56
## 10.25.1.57

# Here's another example of host ranges, this time there are no
# leading 0s:

## db-[99:101]-node.example.com

```

Notice that we added the address 127.0.0.1 to the file /etc/ansible/hosts, all the other lines are commented out.


### Testing first ansible ad-hoc ping command

```
[cloud_user@da503752af1c ~]$ ansible all -m ping
The authenticity of host '127.0.0.1 (127.0.0.1)' can't be established.
ECDSA key fingerprint is SHA256:tlHLk4erKleFWTPy92Dff+4rnQRN1ewpNfekEcweVy4.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
127.0.0.1 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": false,
    "ping": "pong"
}
```



### Listing all nodes set to hosts file:

```
[cloud_user@da503752af1c ~]$ ansible all --list-hosts
  hosts (1):
    127.0.0.1
 ```




## Enabling https port into firewalld

```
[cloud_user@da503752af1c ~]$ ansible all -m firewalld -a "service=https permanent=yes state=enabled" -b
127.0.0.1 | CHANGED => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": true,
    "msg": "Permanent operation, Changed service https to enabled"
```


#### Lets create a nginx yaml file that will install nginx and start the service

```
[cloud_user@da503752af1c ~]$ cat nginx.yaml 
---
- hosts: all
  become: yes
  tasks:
          - name: Install nginx
            yum:
                    name: nginx
                    state: latest
          - name: Start the service
            service: 
                    name: nginx
                    state: started
```

### Running a playboot nginx.yaml that will install nginx and start it

```
[cloud_user@da503752af1c ~]$ ansible-playbook nginx.yaml 

PLAY [all] ***********************************************************************************************************************************************************************************************

TASK [Gathering Facts] ***********************************************************************************************************************************************************************************
ok: [127.0.0.1]

TASK [Install nginx] *************************************************************************************************************************************************************************************
ok: [127.0.0.1]

TASK [Start the service] *********************************************************************************************************************************************************************************
changed: [127.0.0.1]

PLAY RECAP ***********************************************************************************************************************************************************************************************
127.0.0.1                  : ok=3    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```


### getting ansible variables from the ansible node - Ansbile fact

```
[cloud_user@da503752af1c ~]$ ansible all -m setup
127.0.0.1 | SUCCESS => {
    "ansible_facts": {
        "ansible_all_ipv4_addresses": [
            "172.31.118.128"
        ],
        "ansible_all_ipv6_addresses": [
            "fe80::1b:dfff:fe3d:c6bf"
        ],
        "ansible_apparmor": {
            "status": "disabled"
        },
        "ansible_architecture": "x86_64",
        "ansible_bios_date": "10/16/2017",
        "ansible_bios_vendor": "Amazon EC2",
        "ansible_bios_version": "1.0",
        "ansible_board_asset_tag": "i-07a59b0ab82c03c98",
        "ansible_board_name": "NA",
        "ansible_board_serial": "NA",
        "ansible_board_vendor": "Amazon EC2",
        "ansible_board_version": "NA",
        "ansible_chassis_asset_tag": "Amazon EC2",
        "ansible_chassis_serial": "NA",
        "ansible_chassis_vendor": "Amazon EC2",
        "ansible_chassis_version": "NA",
        "ansible_cmdline": {
            "BOOT_IMAGE": "(hd0,msdos1)/boot/vmlinuz-4.18.0-425.19.2.el8_7.x86_64",
            "console": "ttyS0,115200n8",
            "crashkernel": "auto",
            "net.ifnames": "0",
            "no_timer_check": true,
            "nvme_core.io_timeout": "4294967295",
            "nvme_core.max_retries": "10",
            "ro": true,
            "root": "UUID=4b094269-bea5-4dc2-b327-490d7eacc07f"
        },
...
```




### Creating a playbook 

```
[cloud_user@Server1 ~]$ cat DadCorp.yml
---
- hosts: all
  become: yes
  tasks:
    - name: Install Apache
      yum:
        name: httpd
        state: latest
    - name: git checkout the website
      git:
        dest: /var/www/html
        repo: https://github.com/linuxacademy/content-introduction-to-ansible.git
    - name: Start the service
      service:
        name: httpd
        state: started
    - name: Add http port to firewalld
      firewalld:
        service: http
        permanent: yes
        state: enabled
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

# Conditions and looping

## Conditions

Lets start the servers if the server `ansible_host` is iqual to db server

Checking inventory file

```
# Sample Inventory File

# Web Servers
web1 ansible_host=server1.company.com ansible_connection=ssh ansible_user=root ansible_ssh_pass=Password123!
web2 ansible_host=server2.company.com ansible_connection=ssh ansible_user=root ansible_ssh_pass=Password123!
web3 ansible_host=server3.company.com ansible_connection=ssh ansible_user=root ansible_ssh_pass=Password123!

# Database Servers
db1 ansible_host=server4.company.com ansible_connection=winrm ansible_user=administrator ansible_ssh_pass=Password123!

[web_servers]
web1
web2
web3

[db_servers]
db1
```

Now setting condition - when

```
-
    name: 'Execute a script on all web server nodes'
    hosts: all_servers
    tasks:
        -
            service: 'name=mysql state=started'
            when: 'ansible_host == "server4.company.com"'
```


Lets use variable age and set condition to check age < 18 o print child, if age >=18 print adult

```
-
    name: 'Am I an Adult or a Child?'
    hosts: localhost
    vars:
        age: 25
    tasks:
        -
            command: 'echo "I am a Child"'
            when: 'age < 18'
        -
            command: 'echo "I am an Adult"'
            when: 'age >=18'
```


## Conditional to capture output of a file and add the nameserver if that IP doesn't exist

ps: the best way of doing this is using the module lineinfile

```
-
    name: 'Add name server entry if not already entered'
    hosts: localhost
    tasks:
        -
            shell: 'cat /etc/resolv.conf'
            register: command_output
        -
            shell: 'echo "nameserver 10.0.250.10" >> /etc/resolv.conf'
            when: command_output.stdout.find('10.0.250.10') == -1
```


## Using Variables and Loops (with_items) 

```
-
    name: 'Print list of fruits'
    hosts: localhost
    vars:
        fruits:
            - Apple
            - Banana
            - Grapes
            - Orange
    tasks:
        -
            command: 'echo "{{ item }}"'
            with_items:
                "{{ fruits }}"
```

## Installing packages with loop (with_items) and variables 

```
-
    name: 'Install required packages'
    hosts: localhost
    vars:
        packages:
            - httpd
            - binutils
            - glibc
            - ksh
            - libaio
            - libXext
            - gcc
            - make
            - sysstat
            - unixODBC
            - mongodb
            - nodejs
            - grunt
    tasks:
        -
            yum: 'name={{ item }} state=present'
            with_items:
                "{{ packages }}"
```
