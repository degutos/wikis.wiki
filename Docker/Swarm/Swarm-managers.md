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

