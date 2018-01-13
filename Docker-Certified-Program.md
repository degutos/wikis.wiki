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

`[user@andregonzaga1 ~]$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE`




