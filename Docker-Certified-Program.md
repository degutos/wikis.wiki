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
> Using default tag: latest
> latest: Pulling from library/httpd
> f49cf87b52c1: Pull complete 
> 02ca099fb6cd: Pull complete 
> de7acb18da57: Pull complete 
> 770c8edb393d: Pull complete 
> 0e252730aeae: Pull complete 
> 6e6ca341873f: Pull complete 
> 2daffd0a6144: Pull complete 
> Digest: sha256:b5f21641a9d7bbb59dc94fb6a663c43fbf3f56270ce7c7d51801ac74d2e70046
> Status: Downloaded newer image for httpd:latest

     [root@andregonzaga1 devicemapper]# docker images
     REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
     httpd               latest              7239615c0645        6 weeks ago         177MB
     [root@andregonzaga1 devicemapper]# docker container run -d --name webtest httpd
