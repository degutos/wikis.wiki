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



# Docker Marathon From Zero


## Installing Docker on Rocky linux

```
[root@andre-test-fra1-ago-rocky-vsi ~]# dnf config-manager --add-repo=https://download.docker.com/linux/centos/docker-ce.repo
Adding repo from: https://download.docker.com/linux/centos/docker-ce.repo


[root@andre-test-fra1-ago-rocky-vsi ~]# dnf update
Docker CE Stable - x86_64                                                                                                                                           2.2 kB/s |  26 kB     00:11
Dependencies resolved.
Nothing to do.
Complete!
[root@andre-test-fra1-ago-rocky-vsi ~]# dnf install -y docker-ce docker-ce-cli containerd.io
Last metadata expiration check: 0:00:16 ago on Sat 06 Aug 2022 11:51:46 UTC.
Dependencies resolved.
====================================================================================================================================================================================================
 Package                                           Architecture                   Version                                                            Repository                                Size
====================================================================================================================================================================================================
Installing:
 containerd.io                                     x86_64                         1.6.6-3.1.el8                                                      docker-ce-stable                          33 M
 docker-ce                                         x86_64                         3:20.10.17-3.el8                                                   docker-ce-stable                          22 M
 docker-ce-cli                                     x86_64                         1:20.10.17-3.el8                                                   docker-ce-stable                          29 M
Installing dependencies:
...

```

### Checking version and enabling service

```
[root@andre-test-fra1-ago-rocky-vsi ~]# docker --version
Docker version 20.10.17, build 100c701


[root@andre-test-fra1-ago-rocky-vsi ~]# systemctl enable --now docker
Created symlink /etc/systemd/system/multi-user.target.wants/docker.service → /usr/lib/systemd/system/docker.service.
[root@andre-test-fra1-ago-rocky-vsi ~]#

```


### Adding user to group docker

```
[root@andre-test-fra1-ago-rocky-vsi ~]# usermod -aG docker vpcuser
[root@andre-test-fra1-ago-rocky-vsi ~]# id vpcuser
uid=1000(vpcuser) gid=1000(vpcuser) groups=1000(vpcuser),4(adm),190(systemd-journal),991(docker)
```


## Docker basic commands

```
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$ docker images
REPOSITORY   TAG       IMAGE ID   CREATED   SIZE
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$


[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$ docker container run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
2db29710123e: Pull complete
Digest: sha256:53f1bbee2f52c39e41682ee1d388285290c5c8a76cc92b42687eecf38e0af3f0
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

[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$


[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$ docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$

[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$ docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED              STATUS                          PORTS     NAMES
da6faa068fe1   hello-world   "/hello"   About a minute ago   Exited (0) About a minute ago             infallible_swartz
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$


[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$ docker run hello-world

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

[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$


[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$ docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$ docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED          STATUS                      PORTS     NAMES
751ed74a14ca   hello-world   "/hello"   53 seconds ago   Exited (0) 50 seconds ago             stoic_heisenberg
da6faa068fe1   hello-world   "/hello"   2 minutes ago    Exited (0) 2 minutes ago              infallible_swartz
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$


[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$ docker container ls
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$
```

#### How to inspect a docker container

```
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$ docker inspect 751ed74a14ca
[
    {
        "Id": "751ed74a14cac323fee5f33b2a9bd156884b4782423c048123594e56eea50ae7",
        "Created": "2022-08-06T12:04:22.590553984Z",
        "Path": "/hello",
        "Args": [],
        "State": {
            "Status": "exited",
            "Running": false,
            "Paused": false,
            "Restarting": false,
            "OOMKilled": false,
            "Dead": false,
            "Pid": 0,
            "ExitCode": 0,
            "Error": "",
            "StartedAt": "2022-08-06T12:04:24.333102606Z",
            "FinishedAt": "2022-08-06T12:04:24.367015709Z"
        },
        "Image": "sha256:feb5d9fea6a5e9606aa995e879d862b825965ba48de054caab5ef356dc6b3412",
...
```

### Run container in interactive mode

```
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$ docker container run -it ubuntu /bin/bash
Unable to find image 'ubuntu:latest' locally
latest: Pulling from library/ubuntu
d19f32bd9e41: Pull complete
Digest: sha256:34fea4f31bf187bc915536831fd0afc9d214755bf700b5cdb1336c82516d154e
Status: Downloaded newer image for ubuntu:latest
root@b6e6e387b3cf:/#
```

We have ubuntu container and we can run any ubuntu command

```
root@b6e6e387b3cf:/# apt update
Get:1 http://security.ubuntu.com/ubuntu jammy-security InRelease [110 kB]
Get:2 http://archive.ubuntu.com/ubuntu jammy InRelease [270 kB]
Get:3 http://archive.ubuntu.com/ubuntu jammy-updates InRelease [114 kB]
Get:4 http://archive.ubuntu.com/ubuntu jammy-backports InRelease [99.8 kB]


root@b6e6e387b3cf:/# apt install curl
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  ca-certificates libbrotli1 libcurl4 libldap-2.5-0 libldap-common libnghttp2-14 libpsl5 librtmp1 libsasl2-2 libsasl2-modules libsasl2-modules-db libssh-4 openssl publicsuffix
Suggested packages:
  libsasl2-modules-gssapi-mit | libsasl2-modules-gssapi-heimdal libsasl2-modules-ldap libsasl2-modules-otp libsasl2-modules-sql
The following NEW packages will be installed:
  ca-certificates curl libbrotli1 libcurl4 libldap-2.5-0 libldap-common libnghttp2-14 libpsl5 librtmp1 libsasl2-2 libsasl2-modules libsasl2-modules-db libssh-4 openssl publicsuffix
0 upgraded, 15 newly installed, 0 to remove and 1 not upgraded.
Need to get 2970 kB of archives.
After this operation, 7063 kB of additional disk space will be used.
Do you want to continue? [Y/n] y
...
```

#### Running MongoDB container

```
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$ docker container run -e MONGO_INITDB_ROOT_USERNAME=mongouser -e MONGO_INITDB_ROOT_PASSWORD=mongopwd mongo
Unable to find image 'mongo:latest' locally
latest: Pulling from library/mongo
3b65ec22a9e9: Pull complete
...
```

Note: we can check the mongo image doc in hub.docker.com https://hub.docker.com/_/mongo on the session "Environment Variables"

To run container in daemon mode

```
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$ docker container run -d  -e MONGO_INITDB_ROOT_USERNAME=mongouser -e MONGO_INITDB_ROOT_PASSWORD=mongopwd mongo
1c9108e97badc44dadde8b83809bade4fe18701c158abaf730a7a0a4bf9e40a6
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$

```


Now we see it running

```
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$ docker container ls
CONTAINER ID   IMAGE     COMMAND                  CREATED              STATUS              PORTS       NAMES
1c9108e97bad   mongo     "docker-entrypoint.s…"   About a minute ago   Up About a minute   27017/tcp   jolly_agnesi
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$
```


#### Stop a container

```
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$ docker container stop 6a0cfb5a65fd
6a0cfb5a65fd
```

#### showing only IDs

```
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$ docker container ls -aq
6a0cfb5a65fd
1c9108e97bad
0598e8f09a1e
b6e6e387b3cf
```


#### Remove all containers

```
[vpcuser@andre-test-fra1-ago-rocky-vsi ~]$ docker container rm $(docker container ls -aq)
6a0cfb5a65fd
1c9108e97bad
0598e8f09a1e
b6e6e387b3cf
```


## Creating a container from an image

```
$ vi Dockerfile
```

Content:
```
FROM python
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . /app
CMD ["gunicorn" , "--bind" , "0.0.0.0:5000", "-c", "config.py", "app:app"]
```

Creating the image now

```
$ docker build -t degutos/rotten-potatos:v1 -f Dockerfile .
[+] Building 49.2s (7/9)
 => [internal] load build definition from Dockerfile                                                                                                                                           0.0s
 => => transferring dockerfile: 216B                                                                                                                                                           0.0s
 => [internal] load .dockerignore                                                                                                                                                              0.0s
 => => transferring context: 2B                                                                                                                                                                0.0s
 => [internal] load metadata for docker.io/library/python:latest                                                                                                                               3.2s
 => [1/5] FROM docker.io/library/python@sha256:f64fb374cbdd29c0a1d07a5cd1a89d198dd58a67803df7345fb2d807ffb087f8                                                                               22.3s
 => => resolve docker.io/library/python@sha256:f64fb374cbdd29c0a1d07a5cd1a89d198dd58a67803df7345fb2d807ffb087f8                                                                                0.0s
...
=> [internal] load build context                                                                                                                                                              0.2s
 => => transferring context: 14.56MB                                                                                                                                                           0.2s
 => [2/5] WORKDIR /app                                                                                                                                                                         0.1s
 => [3/5] COPY requirements.txt .                                                                                                                                                              0.0s
 => [4/5] RUN pip install -r requirements.txt                                                                                                                                                 39.0s
 => [5/5] COPY . /app                                                                                                                                                                          0.1s
 => exporting to image                                                                                                                                                                         0.6s
 => => exporting layers                                                                                                                                                                        0.6s
 => => writing image sha256:a2437cbd8b6f94fb2b7a9c07dd8f1d4e7310da5115aec396ebe60f344b825343                                                                                                   0.0s
 => => naming to docker.io/degutos/rotten-potatos:v1                                                                                                                                           0.0s

```

##### Listing images created/downloaded

```
$ docker images
REPOSITORY                                                               TAG       IMAGE ID       CREATED         SIZE
degutos/rotten-potatos                                                   v1        a2437cbd8b6f   3 minutes ago   1.02GB
wcp-genctl-docker-local.artifactory.swg-devops.com/genctl-cd/mds-image   3.12.0    eb95630317d8   5 months ago    1.29GB
```





#### NAMING IMAGE

```
NAMESPACE : REPOSITORIO : TAG
```


## Port binding

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container run -d -p 8080:80 nginx
c7b92d1f359454795376f9cbbf95eb002599d9a423865d320a1587aeb2e4f5fc
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$


[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ curl http://localhost:8080
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```


### Removing all container with force option

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container rm -f $(docker container ls -aq)
c7b92d1f3594
72c591865442
b2cae4b70a8d
```



### Creating postgres container

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container run -d -p 5432:5432 -e POSTGRES_PASSWORD=Iniciativa1234  -e POSTGRES_DB=aula-iniciativa -e POSTGRES_USER=iniciativadevops postgres
Unable to find image 'postgres:latest' locally
latest: Pulling from library/postgres
1efc276f4ff9: Already exists
66c520df917d: Pull complete
5b124e6748c9: Pull complete
1a06bb042d01: Pull complete
e3849c675ec5: Pull complete
d3b2eaf1435b: Pull complete
074399829dc9: Pull complete
6feb085525d8: Pull complete
02f61377c93d: Pull complete
d639033f0429: Pull complete
1a040507c35b: Pull complete
aa2ec30a462d: Pull complete
11209ef4fb4e: Pull complete
Digest: sha256:9ceb24f8c5f15c053d973a3610866f473690875dc13eb3282b45302189321040
Status: Downloaded newer image for postgres:latest
11dc449f65155da3cdee10cec8f2505b47cbd7fe8f636a77377bddec2a920b3c
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$
```

### Building my own image

```
$ vim Dockerfile
FROM ubuntu
RUN apt update && apt install curl vim -y

[vpcuser@andre-test-fra1-ago-rocky-vsi aula]$ docker build -t ubuntu-curl .
Sending build context to Docker daemon  2.048kB
Step 1/2 : FROM ubuntu
 ---> df5de72bdb3b
Step 2/2 : RUN apt update && apt install curl vim -y
 ---> Running in 43b25991fe79
...


[vpcuser@andre-test-fra1-ago-rocky-vsi aula]$ docker image ls
REPOSITORY               TAG       IMAGE ID       CREATED          SIZE
ubuntu-curl              latest    4f04f2d29785   55 seconds ago   179MB
```

### Renaming an image tag

```
[vpcuser@andre-test-fra1-ago-rocky-vsi aula]$ docker tag degutos/ubuntu-curl degutos/ubuntu-curl:v1
[vpcuser@andre-test-fra1-ago-rocky-vsi aula]$ docker image ls
REPOSITORY               TAG       IMAGE ID       CREATED          SIZE
degutos/ubuntu-curl      latest    4f04f2d29785   12 minutes ago   179MB
degutos/ubuntu-curl      v1        4f04f2d29785   12 minutes ago   179MB
```

### Connecting into docker hub authenticating to upload images

```
[vpcuser@andre-test-fra1-ago-rocky-vsi aula]$ docker login
Login with your Docker ID to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com to create one.
Username: degutos
Password:
WARNING! Your password will be stored unencrypted in /home/vpcuser/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store

Login Succeeded

```


### Uploading the image to docker hub

```
[vpcuser@andre-test-fra1-ago-rocky-vsi aula]$ docker push degutos/ubuntu-curl:v1
The push refers to repository [docker.io/degutos/ubuntu-curl]
88cb2368dcbe: Pushed
629d9dbab5ed: Mounted from library/ubuntu
v1: digest: sha256:b5c0ea967a642ff9fc8e12ec914979b8978caa9f43a1fb8151ce333b50b6de7d size: 741
```

Then we access https://hub.docker.com/repositories to confirm the new image is there


```
[vpcuser@andre-test-fra1-ago-rocky-vsi aula]$ docker push degutos/ubuntu-curl:latest
The push refers to repository [docker.io/degutos/ubuntu-curl]
88cb2368dcbe: Layer already exists
629d9dbab5ed: Layer already exists
latest: digest: sha256:b5c0ea967a642ff9fc8e12ec914979b8978caa9f43a1fb8151ce333b50b6de7d size: 741
```


### downloading the image and running a container

```
[vpcuser@andre-test-fra1-ago-rocky-vsi aula]$ docker container run -it degutos/ubuntu-curl:v1
root@38221cf58882:/#
root@38221cf58882:/# curl
curl: try 'curl --help' or 'curl --manual' for more information
```


### Removing all images downloaded

```
$ docker image prune
```


# Lab - Creating application with db using containers

## Application rotten-potatoes in python

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ cat Dockerfile
FROM python
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . /app
CMD ["gunicorn" , "--bind" , "0.0.0.0:5000", "-c", "config.py", "app:app"]
```

## Running mongodb 

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container run -d -p 27017:27017 -e MONGO_INITDB_ROOT_USERNAME=mongouser -e MONGO_INITDB_ROOT_PASSWORD=mongopwd mongo
39dc348ebf5c77dc61e4271ad9186d7b0acd962308f155119b81dc8988edd0f6

[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container ls
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS                                           NAMES
39dc348ebf5c   mongo     "docker-entrypoint.s…"   32 seconds ago   Up 29 seconds   0.0.0.0:27017->27017/tcp, :::27017->27017/tcp   adoring_yonath
```


Note: with the below command we can inspect the container and see the iP address, although we should not use the container ip address to access the resource

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container ls
```


## Creating a network

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker network create rotten-network
ca8fe03dd2ac002554df16efaf84bf9d0f0bbdff8afa42c22a0377782a2829c9
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker network ls
NETWORK ID     NAME             DRIVER    SCOPE
22975de939fc   bridge           bridge    local
3f5522eff4d3   host             host      local
f38da720a5cf   none             null      local
ca8fe03dd2ac   rotten-network   bridge    local
```

## Creating a DB with name and network recently created

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container run -d -p 27017:27017 -e MONGO_INITDB_ROOT_USERNAME=mongouser -e MONGO_INITDB_ROOT_PASSWORD=mongopwd --name mongodb --network=rotten-network mongo
26242a6ae31865bebc6c39bdf45485daaf73b4671e02e6352375e033057b76ab

[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container ls
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS                                           NAMES
26242a6ae318   mongo     "docker-entrypoint.s…"   13 seconds ago   Up 10 seconds   0.0.0.0:27017->27017/tcp, :::27017->27017/tcp   mongodb
```


## Creating application container to access mongodb container

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container run -p 5000:5000 -e MONGODB_HOST=mongodb --network=rotten-network -e MONGODB_USERNAME=mongouser -e MONGODB_PASSWORD=mongopwd -d degutos/rotten-potatoes:v1
df5afbbeddd89f71e872faa6afdd1ba73ecb0238c1426cef7fcff848462c9167
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container ls
CONTAINER ID   IMAGE                       COMMAND                  CREATED         STATUS         PORTS                                           NAMES
df5afbbeddd8   degutos/rotten-potatos:v1   "gunicorn --bind 0.0…"   7 seconds ago   Up 4 seconds   0.0.0.0:5000->5000/tcp, :::5000->5000/tcp       admiring_euler
26242a6ae318   mongo                       "docker-entrypoint.s…"   3 minutes ago   Up 3 minutes   0.0.0.0:27017->27017/tcp, :::27017->27017/tcp   mongodb

```

Realize that we are accessing the hostname called mongodb and using the same networking rotten-network


Note: once the two containers are running we can open the browser and access the ip address on port 5000 which is he application port set on the container




## Persisting data creating a volume

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container run -d -p 27017:27017 -e MONGO_INITDB_ROOT_USERNAME=mongouser -e MONGO_INITDB_ROOT_PASSWORD=mongopwd --name mongodb --network=rotten-network -v "$(pwd)/mongodb:/data/db"  mongo
b89dd31c3f3d229390e723fdeb2a7bdbbed3912f12f8a1e3d37bd496c50ddd54
```

After that we can create the application container again to populate the DB again.


## Deleting your DB container and recreating with persistent volume.

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container rm -f b89dd31c3f3d
b89dd31c3f3d


[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container run -d -p 27017:27017 -e MONGO_INITDB_ROOT_USERNAME=mongouser -e MONGO_INITDB_ROOT_PASSWORD=mongopwd --name mongodb --network=rotten-network -v "$(pwd)/mongodb:/data/db"  mongo
e66f92d5d8f2991a7016ac4a433dda02781ba11cff871f16a6d02e2ab4c1b4fd
```



## Creating a volume

This is the better approach to use in container. Instead of doing a bind of volume like the previously example we can create a volume. Before that we will remove the old DB directory

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ sudo rm -rf mongodb
```

Now we create a new volume

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker volume create mongo-vol
mongo-vol
```


### Creating a container with the volume created


```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container run -d -p 27017:27017 -e MONGO_INITDB_ROOT_USERNAME=mongouser -e MONGO_INITDB_ROOT_PASSWORD=mongopwd --name mongodb --network=rotten-network -v "mongo-vol:/data/db" mongo
9f30c7111bd8c36e04d236593483d27040848dff8e68aaf27b74cf1b3ec90eae

[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker ps
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS                                           NAMES
9f30c7111bd8   mongo     "docker-entrypoint.s…"   22 seconds ago   Up 20 seconds   0.0.0.0:27017->27017/tcp, :::27017->27017/tcp   mongodb
```

Now we also recreate the application container to populate db again

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container run -p 5000:5000 -e MONGODB_HOST=mongodb --network=rotten-network -e MONGODB_USERNAME=mongouser -e MONGODB_PASSWORD=mongopwd -d degutos/rotten-potatoes:v1
11b7cdfc7d49cbfaf7a7753e88183eb8ddf104844d87f1dba4cc069715f9bb3a
```

Now we don't see the volume dir created under the directory and it is actually been controlled by the docker engine

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ ls
app.py  config.py  Dockerfile  middleware.py  models  mongodb.py  movies.yaml  requirements.txt  static  templates
```


## Sending an image to repository in docker hub

First think you will to need to authenticate with your Docker Hub credentials and then use the docker push to upload your image

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker login
Authenticating with existing credentials...
WARNING! Your password will be stored unencrypted in /home/vpcuser/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store

Login Succeeded


[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker push degutos/rotten-potatoes:v1
The push refers to repository [docker.io/degutos/rotten-potatoes]
65029c03d3fa: Pushed
de4b288f9fe8: Pushed
8b710e43122a: Pushed
c4ba78e3d563: Pushed
4774404eb2a2: Mounted from library/python
e6d24c64fbaa: Mounted from library/python
97ee99dde19f: Mounted from library/python
2143381c9922: Mounted from library/python
12228ba7a3b1: Mounted from library/python
9b55156abf26: Mounted from library/python
293d5db30c9f: Mounted from library/python
03127cdb479b: Mounted from library/python
9c742cd6c7a5: Mounted from library/python
v1: digest: sha256:8836439f16f1eec39b7fbbc3ec70786e3946628d6ebba35dd6b3e2453e31651a size: 3056
```




# Docker Compose


Docker compose is a file that create docker creating steps, it is not related to kubernetes or swarm.

Lets say we want to create this scenario

Docker volume create
Docker network create
Docker container run mongo
Docker container run application

Now we can use docker compose to do all these steps for us

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ vi docker-compose.yaml
```

Let check the content 
```
version: '3'

networks:
  rotten-potatoes:
    driver: bridge

volumes:
  mongo-vol:

services:
  mongodb:
    image: mongo
    ports:
      - 27017:27017
    volumes:
      - mongo-vol:/data/db
    networks:
      - rotten-potatoes
    environment:
      MONGO_INITDB_ROOT_USERNAME: mongouser
      MONGO_INITDB_ROOT_PASSWORD: mongopwd

  web:
    image: degutos/rotten-potatoes:v1
    ports:
      - 5000:5000
    networks:
      - rotten-potatoes
    environment:
      MONGODB_HOST: mongodb
      MONGODB_USERNAME: mongouser
      MONGODB_PASSWORD: mongopwd
```




Lets delete every container existent 

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container rm -f $(docker container ls -aq)
11b7cdfc7d49
9f30c7111bd8
301c22f3ddd5
957299fa51f4
```

### Installing docker compose on rocky linux

[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ dnf install -y curl
Error: This command has to be run with superuser privileges (under the root user on most systems).
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ sudo dnf install -y curl
Last metadata expiration check: 2:19:10 ago on Fri 12 Aug 2022 10:00:46 AM UTC.
Package curl-7.61.1-22.el8_6.3.x86_64 is already installed.
Dependencies resolved.
Nothing to do.
Complete!


[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:--  0:00:05 --:--:--     0
100 12.1M  100 12.1M    0     0   746k      0  0:00:16  0:00:16 --:--:-- 2780k
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ sudo chmod +x /usr/local/bin/docker-compose
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$


[vpcuser@andre-test-fra1-ago-rocky-vsi bin]$ docker-compose --version
docker-compose version 1.29.2, build 5becea4c
```


### Running docker compose 

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker-compose up -d
Creating network "src_rotten-potatoes" with driver "bridge"
Creating volume "src_mongo-vol" with default driver
Creating src_mongodb_1 ... done
Creating src_web_1     ... done
Attaching to src_web_1, src_mongodb_1
```


Lets kill all the resources created with docker compose

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker-compose down
Stopping src_mongodb_1 ... done
Stopping src_web_1     ... done
Removing src_mongodb_1 ... done
Removing src_web_1     ... done
Removing network src_rotten-potatoes
```

Now we can run docker compose again and check container running again

```
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker-compose up -d
Creating network "src_rotten-potatoes" with driver "bridge"
Creating src_web_1     ... done
Creating src_mongodb_1 ... done


[vpcuser@andre-test-fra1-ago-rocky-vsi src]$ docker container ls
CONTAINER ID   IMAGE                        COMMAND                  CREATED          STATUS         PORTS                                           NAMES
d932297eebfb   degutos/rotten-potatoes:v1   "gunicorn --bind 0.0…"   10 seconds ago   Up 5 seconds   0.0.0.0:5000->5000/tcp, :::5000->5000/tcp       src_web_1
f832acc813be   mongo                        "docker-entrypoint.s…"   10 seconds ago   Up 5 seconds   0.0.0.0:27017->27017/tcp, :::27017->27017/tcp   src_mongodb_1
[vpcuser@andre-test-fra1-ago-rocky-vsi src]$
```






