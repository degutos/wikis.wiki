# Docker Container 

## Pre-requisite

We will consider a scenario with 03 vm's  running as a server, these servers will be called managers, each server  will provide containers to run the micro-service.

Lets consider 
- server1 - **manager**
- server2
- server3

  
## How to Install Docker Container

Run the follow command as root in each server:

`curl -fsSL http://get.docker.com | sh`

Confirm that the **Docker** has been installed:

`root@ip-172-31-45-222:~# docker ps`


Docker init in the manager

`docker swarm init`

`docker swarm join-token manager`


At this moment the docker will give us the command to be run in the second manager or many manager we have:

    docker swarm join --token SWMTKN-1-14kbls90p7guyvek155xsy01d6mu49gdij85ovlz44konj33ix-5m1dbzcauogv1n51ys6s6btnu 172.31.45.222:2377



List all nodes 

`docker node ls` 

List services 

`docker service ls`

Create service

`docker service create --name webserver --replicas 2 -p 8080:80 nginx`  

Checking logs 

`docker service logs -f webserver` 

To scale your container 

`docker service scale webserver=10`











    


