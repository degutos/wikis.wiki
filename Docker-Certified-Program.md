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

*** Docker images are storied in 
  
     > [root@andregonzaga1 docker]# cd /var/lib/docker/
>      [root@andregonzaga1 docker]# ll
>      total 0
> drwx------. 2 root root 23 Jan 19 20:44 builder
> drwx--x--x. 3 root root 19 Jan 19 20:44 containerd
> drwx------. 2 root root  6 Jan 19 20:44 containers
> drwx------. 4 root root 40 Jan 19 20:44 devicemapper
> drwx------. 3 root root 25 Jan 19 20:44 image
> drwxr-x---. 3 root root 18 Jan 19 20:44 network
> drwx------. 4 root root 30 Jan 19 20:44 plugins
> drwx------. 2 root root  6 Jan 23 13:13 runtimes
> drwx------. 2 root root  6 Jan 19 20:44 swarm
> drwx------. 2 root root  6 Jan 23 13:13 tmp
> drwx------. 2 root root  6 Jan 19 20:44 trust
> drwx------. 2 root root 24 Jan 19 20:44 volumes


