# Set Up and Configure Universal Control Plane (UCP) and Docker Trusted Repository (DTR) for Secure Cluster Management

```We need at least 2GB of RAM for set up this service in a test environment.```

```We also need our cluster swarm working and install the UCP in the manager as a container and not as a service```

## Set up UCP

### Installing UCP in Manager host

```[user@andregonzaga1 ~]$ docker container run --rm -it --name ucp -v /var/run/docker.sock:/var/run/docker.sock  docker/ucp:2.2.4 install --host-address 172.31.118.110 --interactive```

- The IP here is the `manager` IP

### Set up `/etc/hosts` in worker node


```[user@andregonzaga2 ~]$ vim /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
172.31.118.110          andregonzaga1.mylabserver.com    #Enter with Manager IP
172.31.118.110          ucp.example.com                  
172.31.31.178           andregonzaga2.mylabserver.com    # Enter with worker IP
172.31.31.178           dtr.example.com
172.31.100.212          andregonzaga3.mylabserver.com    # Enter with worker IP
```

## Set up DTR on Worker node

```docker run -it --rm docker/dtr install --ucp-node andregonzaga2.mylabserver.com --ucp-username admin --ucp-url https://andregonzaga1.mylabserver.com --ucp-insecure-tls```

- Here we enter first with our local DTR address `andregonzaga2`  and then with the UCP server `andregonzaga1`

## Set up our local host

- In our localhost we need create an entrance in `/etc/hosts`. 
    - Add Ip and node ucp.example.com
    - Add IP and node dtr.example.com

- Through our Web Browser access those two address. Accept certificate if prompted. 
- We can register this service for 30 days free and get hid of message on application


