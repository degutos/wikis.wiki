## Installation

- Checking dependencies packages
```
[cloud_user@andregonzaga1c ~]$ cat /etc/redhat-release
CentOS Linux release 7.6.1810 (Core)
[cloud_user@andregonzaga1c ~]$ sudo yum install -y yum-utils device-mapper-persistent-data lvm2
```


- Adding docker repository file 
```
[cloud_user@andregonzaga1c ~]$ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
Loaded plugins: fastestmirror
adding repo from: https://download.docker.com/linux/centos/docker-ce.repo
grabbing file https://download.docker.com/linux/centos/docker-ce.repo to /etc/yum.repos.d/docker-ce.repo
repo saved to /etc/yum.repos.d/docker-ce.repo
```

- Installing Docker
```
[cloud_user@andregonzaga1c ~]$ yum install docker-ce
Loaded plugins: fastestmirror
You need to be root to perform this command.
[cloud_user@andregonzaga1c ~]$ sudo !!
sudo yum install docker-ce
Loaded plugins: fastestmirror
Loading mirror speeds from cached hostfile
```
## Installing docker by Script

```
[cloud_user@andregonzaga1c /]$ wget -qO- https://get.docker.com |sh
```


- Starting docker and enabling to boot start
```
[cloud_user@andregonzaga1c ~]$ sudo systemctl enable --now docker
```

- Checking docker version installed
```
[cloud_user@andregonzaga1c ~]$ docker --version
Docker version 18.09.6, build 481bc77156
```

## Running first Docker container 

```
[cloud_user@andregonzaga1c ~]$ sudo docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
1b930d010525: Pull complete
Digest: sha256:41a65640635299bab090f783209c1e3a3f11934cf7756b09cb2f1e02147c6ed8
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

### Setting up normal user to run docker

- To run docker a normal user needs to be part of the docker group

```
[cloud_user@andregonzaga1c ~]$ sudo usermod -a -G docker cloud_user
```
- Checking the user belongs to docker group

```
[cloud_user@andregonzaga1c ~]$ id
uid=1002(cloud_user) gid=1003(cloud_user) groups=1003(cloud_user),10(wheel),987(docker) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
```


