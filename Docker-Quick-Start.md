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










