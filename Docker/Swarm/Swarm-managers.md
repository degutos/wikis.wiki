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

