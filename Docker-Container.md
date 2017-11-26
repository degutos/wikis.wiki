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


>CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
02015d69d727        nginx:latest        "nginx -g 'daemon of…"   About an hour ago   Up About an hour    80/tcp              webserver.4.wgg7425qdsrd6ybuhz3ei2j5d
d43af81db55b        nginx:latest        "nginx -g 'daemon of…"   About an hour ago   Up About an hour    80/tcp              webserver.6.ny8i97pk6lc8bfoen7hlntelo
eae57f909192        nginx:latest        "nginx -g 'daemon of…"   About an hour ago   Up About an hour    80/tcp              webserver.2.lxqeq65jjsw698ahekl0ycdyh>



    


