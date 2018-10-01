# Docker Certified Program

# Docker Installation

- Run the installation as a root

`curl -fsSL https://get.docker.com | sh`

## Installing docker in a manual way

### Installing dependencies 

- Run the installation as a root

`sudo su -`

`yum install -y yum-utils device-mapper-persistent-data lvm2`

### Enabling Repository

    yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

### Installing Docker CE

`yum install docker-ce`

`systemctl enable docker`

`systemctl start docker`

`systemctl status docker`

### Adding normal user to docker group

`usermod -aG docker user`

- Connect again to the new user and test docker
 

       [user@andregonzaga1 ~]$ docker images
       REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE


## Installing `docker` in a Ubuntu/Debian distro

### Install dependent packages 
`apt-get install apt-transport-https ca-certificates curl software-properties-common`

### Download gpg key
`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add - `

### Add new repository to repo.list
`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`

### Install package docker-ce
`apt-get update`

`apt-get install docker-ce`


### Add user to docker group
`usermod -aG docker user`


# Docker Storage driver

### Check current driver

     [root@andregonzaga1 devicemapper]# docker info | grep Storage
      WARNING: devicemapper: usage of loopback devices is strongly discouraged for production use.
         Use `--storage-opt dm.thinpooldev` to specify a custom block storage device.
      Storage Driver: devicemapper

* `devicemapper` is the default and supported driver to use

### To change the `storage driver` 

     [root@andregonzaga1 devicemapper]# cd /etc/docker
     [root@andregonzaga1 docker]# ls
     key.json
     [root@andregonzaga1 docker]# vim daemon.json
     {
        "storage-driver":"devicemapper"
     }

### Restart docker after change

`systemctl restart docker`

*** When changing the storage driver all current images will not be available anymore to use

*** Docker images are stored in 
  
     [root@andregonzaga1 docker]# cd /var/lib/docker/


# Configuring Logging Drivers (Syslog, JSON-File, etc.)

      [root@andregonzaga1 devicemapper]# docker info | grep -i logging
      WARNING: devicemapper: usage of loopback devices is strongly discouraged for production use.
         Use `--storage-opt dm.thinpooldev` to specify a custom block storage device.
      Logging Driver: json-file

      [root@andregonzaga1 devicemapper]# docker images
      REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE


      [root@andregonzaga1 devicemapper]# docker image pull httpd


     [root@andregonzaga1 devicemapper]# docker images
     REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
     httpd               latest              7239615c0645        6 weeks ago         177MB
     [root@andregonzaga1 devicemapper]# docker container run -d --name webtest httpd

     [root@andregonzaga1 devicemapper]# docker ps
     CONTAINER ID        IMAGE               COMMAND              CREATED             STATUS              PORTS               
     NAMES
     d44dcfa80162        httpd               "httpd-foreground"   7 minutes ago       Up 7 minutes        80/tcp              
     webtest
     

       root@andregonzaga1 devicemapper]# docker inspect webtest | grep -i ipaddr
            "SecondaryIPAddresses": null,
            "IPAddress": "172.17.0.2",
                    "IPAddress": "172.17.0.2",


      elinks http://172.17.0.2


      [root@andregonzaga1 devicemapper]# docker logs webtest
      AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.17.0.2. Set 
      the 'ServerName' directive globa
      lly to suppress this message
      AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.17.0.2. Set 
      the 'ServerName' directive globa
      lly to suppress this message
      [Tue Jan 23 14:38:56.539750 2018] [mpm_event:notice] [pid 1:tid 140291102427008] AH00489: Apache/2.4.29 
      (Unix) configured -- resuming normal 
      operations
      [Tue Jan 23 14:38:56.544919 2018] [core:notice] [pid 1:tid 140291102427008] AH00094: Command line: 'httpd -D 
      FOREGROUND'
      172.17.0.1 - - [23/Jan/2018:14:41:11 +0000] "GET / HTTP/1.1" 200 45

### Enabling host machine to receive Logs from the container

`[root@andregonzaga1 devicemapper]# vi /etc/rsyslog.conf`

Remove the comment for the 2 lines below:
 
     # Provides UDP syslog reception
     $ModLoad imudp
     $UDPServerRun 514

`[root@andregonzaga1 devicemapper]# systemctl restart rsyslog`

       [root@andregonzaga1 docker]# vi daemon.json
       {
		"log-driver":"syslog",
		"log-opts":{
		        "syslog-address": "udp://172.31.104.123:514"
		        }
	}

Checking if the logging driver has changed

	root@andregonzaga1 docker]# systemctl restart docker
	[root@andregonzaga1 docker]# docker info | grep -i logging
	WARNING: devicemapper: usage of loopback devices is strongly discouraged for production use.
		 Use `--storage-opt dm.thinpooldev` to specify a custom block storage device.
	Logging Driver: syslog


Starting new container 


	[root@andregonzaga1 docker]# docker container run -d --name testweb -p 80:80 httpd
	dd414199789ddb96135419f3d5b282adfe71aafab6d8b2974214430cc29e43b2
	[root@andregonzaga1 docker]# docker ps
	CONTAINER ID        IMAGE               COMMAND              CREATED             STATUS              PO
	RTS                NAMES
	dd414199789d        httpd               "httpd-foreground"   4 seconds ago       Up 2 seconds        0.
	0.0.0:80->80/tcp   testweb

Access the container through the port 80
`[root@andregonzaga1 docker]# elinks http://172.31.104.123`

Check you log and will see the previously access 

`[root@andregonzaga1 docker]# tail -f /var/log/messages`

	Feb 26 18:31:56 andregonzaga1.mylabserver.com dd414199789d[2874]: AH00558: httpd: Could not reliably de
	termine the server's fully qualified domain name, using 172.17.0.2. Set the 'ServerName' directive glob
	ally to suppress this message
	Feb 26 18:31:56 andregonzaga1.mylabserver.com dd414199789d[2874]: [Mon Feb 26 18:31:56.373517 2018] [mp
	m_event:notice] [pid 1:tid 139673470834560] AH00489: Apache/2.4.29 (Unix) configured -- resuming normal
	 operations
	Feb 26 18:31:56 andregonzaga1.mylabserver.com dd414199789d[2874]: [Mon Feb 26 18:31:56.378905 2018] [co
	re:notice] [pid 1:tid 139673470834560] AH00094: Command line: 'httpd -D FOREGROUND'
	Feb 26 18:31:58 andregonzaga1 avahi-daemon[646]: Registering new address record for fe80::3ccb:33ff:fed
	d:73f0 on veth404ef90.*.
	Feb 26 18:33:14 andregonzaga1 amazon-ssm-agent: 2018-02-26 18:33:14 INFO [instanceID=i-05dfad75c7e35399
	6] [HealthCheck] HealthCheck reporting agent health.
	Feb 26 18:35:28 andregonzaga1.mylabserver.com dd414199789d[2874]: 172.31.104.123 - - [26/Feb/2018:18:35
	:28 +0000] "GET / HTTP/1.1" 200 45


How to change your driver manually for specific container

     user@andregonzaga1 ~]$ docker container run -d  --name testjson --log-driver json-file httpd
     3c1c03654860b06379a5cfe473cf38688e9e718681cd81ca8217680e655deabe


# Setting UP Swarm (Configure Managers)

Check which physical network interface address you want to use for the swarm [e.g. eth0 IP]

E.g. 172.31.16.37


```
root@andregonzaga1 docker]# docker swarm init --advertise-addr 172.31.16.37
Swarm initialized: current node (2krefp5w2qo8rmhc7qt13v9g5) is now a manager.
To add a worker to this swarm, run the following command:
    docker swarm join --token SWMTKN-1-458pkq7alzqz0l3of63w5xfrtnahut600jd3smwnlz487r4egm-9x5vklmhg3ua8
vf94ubfmk9tp 172.31.16.37:2377
To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.
```

PS: Take a note of the above command to add workers to our cluster

### Redisplay our command to join as a worker
In case you lose the above command run the following command to know know the same above command

```
[root@andregonzaga1 docker]# docker swarm join-token worker
To add a worker to this swarm, run the following command:
    docker swarm join --token SWMTKN-1-458pkq7alzqz0l3of63w5xfrtnahut600jd3smwnlz487r4egm-9x5vklmhg3ua8
vf94ubfmk9tp 172.31.16.37:2377
```

### To display command to add new manager into the cluster

PS: Run the above command in the first manager created

```
[root@andregonzaga1 docker]# docker swarm join-token manager
To add a manager to this swarm, run the following command:
    docker swarm join --token SWMTKN-1-458pkq7alzqz0l3of63w5xfrtnahut600jd3smwnlz487r4egm-7ohyus686msha
leytbaq6b9fg 172.31.16.37:2377
```

- The above command provided will be ran into the new manager and then new manager will be the manager with the first manager 



### To get the command to add new worker to the cluster

docker swarm join-token worker

```
[user@andregonzaga1 ~]$ docker swarm join-token worker
To add a worker to this swarm, run the following command:
    docker swarm join --token SWMTKN-1-458pkq7alzqz0l3of63w5xfrtnahut600jd3smwnlz487r4egm-9x5vklmhg3ua8
vf94ubfmk9tp 172.31.16.37:2377
```

### To know the current status of your cluster, how many managers and workers

```
user@andregonzaga1 ~]$ docker node ls
ID                            HOSTNAME                        STATUS              AVAILABILITY        M
ANAGER STATUS      ENGINE VERSION
2krefp5w2qo8rmhc7qt13v9g5 *   andregonzaga1.mylabserver.com   Ready               Active              L
eader              18.06.1-ce
```

### To know more info about the cluster


```
[user@andregonzaga1 ~]$ docker system info 
```

- The output will have in the middle something like

```
Swarm: active
 NodeID: 2krefp5w2qo8rmhc7qt13v9g5
 Is Manager: true
 ClusterID: 5wcekrqdi8uks7nhlc34w2wm4
 Managers: 1
 Nodes: 1
 ```
 
 
### To add new worker to the cluster


```
[root@andregonzaga2 ~]# docker swarm join --token SWMTKN-1-458pkq7alzqz0l3of63w5xfrtnahut600jd3smwnlz48
7r4egm-9x5vklmhg3ua8vf94ubfmk9tp 172.31.16.37:2377
This node joined a swarm as a worker.
```

### Getting current status of the cluster

- Run this in the manager

```
user@andregonzaga1 ~]$ docker node ls
ID                            HOSTNAME                        STATUS              AVAILABILITY        M
ANAGER STATUS      ENGINE VERSION
2krefp5w2qo8rmhc7qt13v9g5 *   andregonzaga1.mylabserver.com   Ready               Active              L
eader              18.06.1-ce
ie4uzm013k9qzdfbbe0vlt4z1     andregonzaga2.mylabserver.com   Ready               Active               
                   18.06.1-ce
ytawjkpdaxf0ujorrdqoigua9     andregonzaga3.mylabserver.com   Ready               Active               
                   18.06.1-ce
```

### To know more info about the cluster

```
[user@andregonzaga1 ~]$ docker system info | more
```

- In the middle of the output we will find something like:

```Swarm: active
 NodeID: 2krefp5w2qo8rmhc7qt13v9g5
 Is Manager: true
 ClusterID: 5wcekrqdi8uks7nhlc34w2wm4
 Managers: 1
 Nodes: 3
 ```
 
                    


















































