# Docker Container and Swarm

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



## How to init the docker and swarm

Docker init in the manager

`docker swarm init`

`docker swarm join-token manager`


At this moment the docker will give us the command to be run in the second manager or many manager we have:

    docker swarm join --token SWMTKN-1-14kbls90p7guyvek155xsy01d6mu49gdij85ovlz44konj33ix-5m1dbzcauogv1n51ys6s6btnu 172.31.45.222:2377



## Basic docker swarm commands 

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

To check details 

`docker service inspec webserver`

To delete your service

`docker service rm webserver`  





### Installing Docker visualizer 

    docker service create --name=viz --publish=8080:8080/tcp  --constraint=node.role==manager --mount=type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock  dockersamples/visualizer


### Installing Docker portainer

    docker service create --name portainer --publish 9000:9000 --constraint 'node.role == manager' --mount type=bind,src=//var/run/docker.sock,dst=/var/run/docker.sock portainer/portainer -H unix:///var/run/docker.sock



## Basic Docker commands

* To list all images
`docker images`

* Create new container 
`docker run -ti --name container1 centos` 

* Check container running
`docker ps`

* To check All container already ran
`docker ps -a`

* To leave the container and leave it running 
`Control + p + q` 

* To inspect container
`docker inspect 02dbba6e9c86` or `docker inspect container1`

### Memory and CPU Share

* To inspect container memory limit
`docker inspect 02dbba6e9c86 | grep -i mem 

* To change memory limit
`docker update 02dbba6e9c86 --memory 512m `

* To change memory limit during container creation 
`docker run -ti --name container1 --memory 512m centos`

* To inspect container cpu limit
`docker inspect 02dbba6e9c86 | grep -i cpu`

* To change cpu limit
`docker update 02dbba6e9c86 --cpu-shares 1024 `

* To change cpu limit during container creation 
`docker run -ti --name container1 --cpu-shares 1024 centos`

    > To share cpu use between 03 containers: being 50% to container1 and 25% to container2 and 25% to container3
    > use cpu-shares 1024 for container1 and cpu-shares 512 for container1 and container2


### Volumes and container data-only
 
* To create a Volume
`docker run -ti --name container1 -v /volume centos`

* To check the Volume inside and outside of the container
`df -h` => inside of the container
`docker inspect -f {{.Mounts}} container2` => outside of the container - in the host server



* To create a volume specifying `source` and `destination` 
`docker run -ti -v /root/docker_vol:/volume --name container2 centos`

docker inspect -f {{.Mounts}} container2



    


