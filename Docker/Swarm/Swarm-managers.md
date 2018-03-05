# Docker Certified Program

# How to initialize the Swarm as a manager

`user@andregonzaga1 ~]$ docker swarm init --advertise-addr 172.31.104.123`

Example:

	user@andregonzaga1 ~]$ docker swarm init --advertise-addr 172.31.104.123
	Swarm initialized: current node (6k0rdesnmsdyjz4b9ss3elus4) is now a manager.
	To add a worker to this swarm, run the following command:
	    docker swarm join --token SWMTKN-1-38qg8lldemscz1oh5cjlzarcfnar6yf6xs0715pj3tivvgkue0-d1yhurjyjc3vq
	jxd2ag1hjd6q 172.31.104.123:2377
	To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.


### If we need to know the command for adding a new worker in case we lose the token

`user@andregonzaga1 ~]$ docker swarm join-token worker`

Example:

	user@andregonzaga1 ~]$ docker swarm join-token worker
	To add a worker to this swarm, run the following command:
	    docker swarm join --token SWMTKN-1-38qg8lldemscz1oh5cjlzarcfnar6yf6xs0715pj3tivvgkue0-d1yhurjyjc3vq
	jxd2ag1hjd6q 172.31.104.123:2377



### How to check the token for the second manager

`[user@andregonzaga1 ~]$ docker swarm join-token manager`

Example:

	[user@andregonzaga1 ~]$ docker swarm join-token manager
	To add a manager to this swarm, run the following command:
	    docker swarm join --token SWMTKN-1-38qg8lldemscz1oh5cjlzarcfnar6yf6xs0715pj3tivvgkue0-b28ax1p2ormzv
	h8tsn8b9xvng 172.31.104.123:2377

### How to check more information about docker swarm cluster

`[root@andregonzaga1 ~]# docker system info | less`
	Containers: 0
	 Running: 0
	 Paused: 0
	 Stopped: 0
	Images: 0
	Server Version: 17.12.1-ce
	Storage Driver: devicemapper
	 Pool Name: docker-202:1-50357151-pool
	 Pool Blocksize: 65.54kB
	 Base Device Size: 10.74GB
	 Backing Filesystem: xfs
	 Udev Sync Supported: true
	 Data file: /dev/loop0
	 Metadata file: /dev/loop1
	 Data loop file: /var/lib/docker/devicemapper/devicemapper/data
	 Metadata loop file: /var/lib/docker/devicemapper/devicemapper/metadata
	 Data Space Used: 11.8MB
	 Data Space Total: 107.4GB
	 Data Space Available: 15.61GB
	 Metadata Space Used: 581.6kB
	 Metadata Space Total: 2.147GB
	 Metadata Space Available: 2.147GB
	 Thin Pool Minimum Free Space: 10.74GB
	 Deferred Removal Enabled: true
	 Deferred Deletion Enabled: true
	 Deferred Deleted Device Count: 0
	 Library Version: 1.02.140-RHEL7 (2017-05-03)
	Logging Driver: json-file
	Cgroup Driver: cgroupfs
	Plugins:
	 Volume: local
	 Network: bridge host macvlan null overlay
	 Log: awslogs fluentd gcplogs gelf journald json-file logentries splunk syslog
	Swarm: active
	 NodeID: dhgb66sw4srgu4pkknmnzd3sd
	 Is Manager: true
	 ClusterID: mlpdx4zo1j137ztmwig2shzuj
	 Managers: 2
	 Nodes: 2
	 Orchestration:
	  Task History Retention Limit: 5
	 Raft:

# How to create a container on a Swarm

### First thing we need an image 

`[user@andregonzaga1 ~]$ docker pull httpd`

	[user@andregonzaga1 ~]$ docker images
	REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
	httpd               latest              01154c38b473        2 weeks ago         177MB

### Lets create a service 

- A service is created in the swarm. We need specify how many replicas we need

`user@andregonzaga1 ~]$ docker service create --name bkweb -p 80:80 --replicas 2 httpd
ovhe29w60kma5h2hbrkupbne6`


### How to check the service

	user@andregonzaga1 ~]$ docker service ls
	ID                  NAME                MODE                REPLICAS            IMAGE               POR
	TS
	ovhe29w60kma        bkweb               replicated          2/2                 httpd:latest        *:8
	0->80/tcp

### How to check all containers running in a service (swarm)

	[user@andregonzaga1 ~]$ docker service ps bkweb
	ID                  NAME                IMAGE               NODE                            DESIRED STA
	TE       CURRENT STATE                ERROR               PORTS
	l4e9h91d977b        bkweb.1             httpd:latest        andregonzaga1.mylabserver.com   Running    
		 Running 2 minutes ago                            
	6718lgeaniy5        bkweb.2             httpd:latest        andregonzaga3.mylabserver.com   Running    
		 Running about a minute ago     



# How to backup and restore a Swarm

- Consider we have a scenario with
   - 01 Manager
   - 02 Workers

	[user@andregonzaga1 ~]$ docker node ls
	ID                            HOSTNAME                        STATUS              AVAILABILITY        M
	ANAGER STATUS
	dhgb66sw4srgu4pkknmnzd3sd *   andregonzaga1.mylabserver.com   Ready               Active              L
	eader
	gb0oc9vpmhhly1z22j9yd349t     andregonzaga2.mylabserver.com   Ready               Active              
	ddj437rp9clrkz77gbfyaw60y     andregonzaga3.mylabserver.com   Ready               Active      

- Our container runs on node andregonzaga1 and andregonzaga3
	
        [user@andregonzaga1 ~]$ docker service ps bkweb
	ID                  NAME                IMAGE               NODE                            DESIRED STA
	TE       CURRENT STATE                ERROR               PORTS
	l4e9h91d977b        bkweb.1             httpd:latest        andregonzaga1.mylabserver.com   Running    
		 Running 2 minutes ago                            
	6718lgeaniy5        bkweb.2             httpd:latest        andregonzaga3.mylabserver.com   Running    
		 Running about a minute ago     

## Backup on Manager Node

### Stop Docker 
`[root@andregonzaga1 ~]# systemctl stop docker`


### Copying /var/lib/docker/swarm to /root/swarm

	[root@andregonzaga1 ~]# cd /var/lib/docker/
	[root@andregonzaga1 docker]# ls
	builder     containers    image    plugins   swarm  trust
	containerd  devicemapper  network  runtimes  tmp    volumes

	[root@andregonzaga1 docker]# cd swarm/
	[root@andregonzaga1 swarm]# ll
	total 8
	drwxr-xr-x. 2 root root  72 Mar  1 18:21 certificates
	-rw-------. 1 root root 153 Mar  5 13:39 docker-state.json
	drwx------. 4 root root  53 Mar  1 18:21 raft
	-rw-------. 1 root root  70 Mar  5 13:39 state.json
	drwxr-xr-x. 2 root root  21 Mar  1 18:21 worker

	[root@andregonzaga1 swarm]# mkdir /root/swarm
	[root@andregonzaga1 swarm]# cd /root/swa
	-bash: cd: /root/swa: No such file or directory
	[root@andregonzaga1 swarm]# cd /root/swarm/
	[root@andregonzaga1 swarm]# cp -rf /var/lib/docker/swarm/ .
	[root@andregonzaga1 swarm]# ll
	total 0
	drwx------. 5 root root 90 Mar  5 14:44 swarm

### Tar the swarm directory on /root/swarm

	[root@andregonzaga1 swarm]# tar cvf swarm.tar swarm/
	swarm/
	swarm/certificates/
	swarm/certificates/swarm-root-ca.crt
	swarm/certificates/swarm-node.key
	swarm/certificates/swarm-node.crt
	swarm/docker-state.json
	swarm/worker/
	swarm/worker/tasks.db
	swarm/raft/
	swarm/raft/snap-v3-encrypted/
	swarm/raft/wal-v3-encrypted/
	swarm/raft/wal-v3-encrypted/0000000000000000-0000000000000000.wal
	swarm/state.json


### Move your Backup to a Fresh new machine

`[root@andregonzaga1 swarm]# scp swarm.tar user@172.31.97.78:`


### Connect to a new fresh machine and unpack your backup

`[root@andregonzaga4 docker]# cp /home/user/swarm.tar /var/lib/docker/`

`[root@andregonzaga4 docker]# tar xvf swarm.tar `

`[root@andregonzaga4 docker]# systemctl restart docker`

### Initialize docker swarm on a new Fresh machine

`[root@andregonzaga4 docker]# docker swarm init --force-new-cluster`

- Docker will run the Swarm and service with 02 replicas in the new Fresh machine


		[root@andregonzaga4 docker]# docker service ls
		ID                  NAME                MODE                REPLICAS            IMAGE               POR
		TS
		ovhe29w60kma        bkweb               replicated          0/2                 httpd:latest        *:8
		0->80/tcp
		[root@andregonzaga4 docker]# docker service ps bkweb
		ID                  NAME                IMAGE               NODE                            DESIRED STA
		TE       CURRENT STATE               ERROR                              PORTS
		obf6bwbibybn        bkweb.1             httpd:latest        andregonzaga4.mylabserver.com   Running    
			 Running 12 seconds ago                                         
		ekd158blngus         \_ bkweb.1         httpd:latest        andregonzaga4.mylabserver.com   Shutdown   
			 Complete 18 seconds ago                                        
		l4e9h91d977b         \_ bkweb.1         httpd:latest        andregonzaga4.mylabserver.com   Shutdown   
			 Failed about a minute ago   "No such container: bkweb.1.l4…"   
		xa9tw9u9rqgb        bkweb.2             httpd:latest        andregonzaga4.mylabserver.com   Running    
			 Running 12 seconds ago                                         
		ob4wepdk2owc         \_ bkweb.2         httpd:latest        andregonzaga4.mylabserver.com   Shutdown   
			 Complete 18 seconds ago                                        
		6718lgeaniy5         \_ bkweb.2         httpd:latest        andregonzaga3.mylabserver.com   Shutdown   
			 Running about an hour ago    




