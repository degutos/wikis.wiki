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

    + `df -h` => inside of the container

    + `docker inspect -f {{.Mounts}} container2` => outside of the container - in the host server



* To create a volume specifying `source` and `destination` 

    + `docker run -ti -v /root/docker_vol:/volume --name container2 centos`


#### Sharing volumes between containers - POSTGRESQL

* 1- Create a container without starting it with a volume attached 

`docker create -v /data --name dbdata centos`

* 2- Create and run a `POSTGRESQL` container with the same volume share

`docker run -d -p 5432:5432 --name pgsql1 --volumes-from dbdados -e POSTGRESQL_USER=docker -e POSTGRESQL_PASS=docker -e POSTGRESQL_DB=docker kamui/postgresql` 

`docker run -d -p 5433:5432 --name pgsql2 --volumes-from dbdados -e POSTGRESQL_USER=docker -e POSTGRESQL_PASS=docker -e POSTGRESQL_DB=docker kamui/postgresql`

>     -d => run as a demon 
>     -p => export a port. Redirect the 5432 host port to 5432 container port
>     -e => export system variable
>     --volumes-from => import volume from specific container


## Dockerfile

> Dockerfile is used when you wish to create a new container and build it with special characteristics 

Create a Dir and a new file called `Dockerfile`

`$ vim Dockerfile`

    FROM debian # What image you wish use as base image
    MAINTAINER Andre degutos.btu@gmail.com # Who creates this Dockerfile
    RUN apt-get update && apt-get install apache2 && apt-get clean # What you wish to do in the container
    ADD my_host_file.txt /directory # Add a file from the host to /directory into the container
    CMD ["sh", "-c", "echo", "$HOME"] # Export variables to ENTRYPOINT e.g. /bin/bash or /usr/bin/apache2ctl
    LABEL Description="This is a label description to write something"
    COPY my_host_file.txt /directory
    ENTRYPOINT ["/usr/bin/apache2ctl", "-D", "FOREGROUND"] # What you wish run when container is up
    ENV meu_nome="Andre Gonzaga" # To pass system variable
    EXPOSE 80 # What port to expose 
    USER deguto # what user you wish to create in the container
    WORKDIR /deguto # Default directory when you login in the system
    VOLUME /volume # The default volume you wish to mount 

### Creating a new Dockerfile

`vim Dockerfile`

    FROM centos

    MAINTAINER Andre Gonzaga degutos.btu@gmail.com

    ADD Dockerfile /root/

    LABEL Description="echo_motion"

    ENTRYPOINT [ "echo", "$HOME", "Eu_estou_testando" ]

    CMD ["-c"]


`docker build -t myimage:1.0 .`

> This command will build our new image called myimage version 1.0
> Important the keep the dot "." as a last parameter which is the path to `Dockfile` 

- Create and run the new container called `contandre` 
`docker run -ti --name contandre myimage:1.0`


    + To check all container including stoped ones `docker ps -a`
    + To delete container stoped `docker rm contandre`
    + to delete image `docker image rm myimage:1.0`


### Creating an apache2 image

`vim Dockerfile`

```
FROM debian
RUN apt-get update  && apt-get install -y apache2  && apt-get clean

ENV APACHE_LOCK_DIR="/var/lock"
ENV APACHE_PID_FILE="/var/run/apache2.pid"
ENV APACHE_RUN_USER="www-data"
ENV APACHE_RUN_GROUP="www-data"
ENV APACHE_LOG_DIR="/var/log/apache2"


LABEL Description="webserver"

ENTRYPOINT ["/usr/sbin/apache2ctl", "-D", "FOREGROUND"]

VOLUME ["/var/www", "/var/log/apache2", "/etc/apache2"]

EXPOSE 80 443 .  
```



    

+ Build your new image `docker build -t webserver:1.0 . `

+ Create and run your new container `docker run -d -p 80:80 --name contandre webserver:1.0`

+ Check process running in the container `docker exec contandre ps -ef `

#### Uploading image to Docker Hub

>`We need a Docker Hub account for this`

+ Authenticate in docker hub with the command `docker login`

+ Change our images's name to matches docker hub pattern `docker tag container_id degutos/webserver:1.0`

+ Uploading image `docker push degutos/webserver:1.0`

+ Deleting local image `docker rmi -f webserver:1.0`

+ Downloading new image from docker hub `docker pull degutos/webserver:1.0`


#### Installing repository local instead using Docker Hub

`docker run -d -p 5000:5000 --name registry --restart=always registry:2`

```
root@master:~/dockerfile3# docker ps
CONTAINER ID        IMAGE                   COMMAND                  CREATED             STATUS              PORTS                         NAMES
54f82a18f1d3        registry:2              "/entrypoint.sh /etc…"   5 seconds ago       Up 4 seconds        0.0.0.0:5000->5000/tcp        registry
```

- Renaming image's tag to the new registry localhost 

```root@master:~/dockerfile3# docker tag 95c495d28441 localhost:5000/webserver:1.0 ```

- Uploading new image to the registry container

```
root@master:~/dockerfile3# docker push localhost:5000/webserver:1.0
The push refers to repository [localhost:5000/webserver]
31fd055c3f93: Pushed
a75caa09eb1f: Pushed
1.0: digest: sha256:a501f82b43a3a98ff05274dcd33200948fcf2be2187de05b6424acabbf8a011b size: 741
```

- To check all images stored in the registry

```
root@master:~/dockerfile3# curl localhost:5000/v2/_catalog
{"repositories":["webserver"]}
```

### Network Docker Commands

```
root@master:~# docker run -ti --name gonzaga --dns 8.8.8.8 --hostname gonzaga --link container1 centos
[root@gonzaga /]# cat /etc/resolv.conf
nameserver 8.8.8.8
[root@gonzaga /]# ping container1
PING container1 (172.17.0.2) 56(84) bytes of data.
64 bytes from container1 (172.17.0.2): icmp_seq=1 ttl=64 time=0.135 ms
64 bytes from container1 (172.17.0.2): icmp_seq=2 ttl=64 time=0.121 ms
^C
--- container1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 999ms
rtt min/avg/max/mdev = 0.121/0.128/0.135/0.007 ms
[root@gonzaga /]# cat /etc/hosts
127.0.0.1	localhost
172.17.0.2	container1 ce71e3f8ad9f
172.17.0.6	gonzaga
```


### Docker Machine

> Docker Machine is a tool that lets you install Docker Engine on virtual hosts, and manage the hosts with docker-machine commands. You can use Machine to create Docker hosts on your local Mac or Windows box, on your company network, in your data center, or on cloud providers like Azure, AWS, or Digital Ocean.

#### How to install Docker-machine in Linux Box

```
wget https://github.com/docker/machine/releases/download/v0.12.2/docker-machine-`uname -s`-`uname -m
mv docker-machine-* /usr/local/bin
cd /usr/local/bin
chmod +x docker-machine-*
ln -s docker-machine-Linux-x86_64 docker-machine
docker-machine --version
```


#### How to install Docker-machine in Windows or Mac Box

- Install [Docker Toolbox](https://docs.docker.com/toolbox/overview/)

#### Create your vm on virtualbox and connect your virtual-machine to it - VBox required on your physical PC 

`docker-machine create --driver virtualbox virtualbox `

- Check all variables set 

`docker-machine env virtualbox`

- Set variable to connect to virtualbox host

`eval $(docker-machine env virtualbox)`

- Check all connections between the physical host and the host vm (VBox)

`docker-machine ls`

- Check all container running

`docker ps`

- Start a new container in the host vm (VBox)

`docker run -ti debian`

- To check host ip

```
Andres-MacBook-Pro:~ andregonzaga$ docker-machine ip virtualbox
192.168.99.102
```
- To connect through ssh into the host vm 
`Andres-MacBook-Pro:~ andregonzaga$ docker-machine ssh virtualbox`

- To know info about the host
`docker-machine inspect virtualbox`

- To stop your host
`docker-machine stop virtualbox`

- To start your host
`docker-machine start virtualbox`







