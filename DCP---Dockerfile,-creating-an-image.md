#### How to create an image

- Create a directory `Dockerfiles` 
- Create a file `Dockerfile`

```
[user@andregonzaga1 Dockerfiles]$ pwd
/home/user/Dockerfiles
[user@andregonzaga1 Dockerfiles]$ ls -l
total 4
-rw-rw-r--. 1 user user 119 Mar 26 14:01 Dockerfile
```

- Content example:

```
# This is a small test Dockerfile
FROM centos:latest
LABEL maintainer="degutos.btu@gmail.com"
run yum update -y
```
#### How to build the image

```
[user@andregonzaga1 Dockerfiles]$ docker build -t customimage:v1 .
```

```
[user@andregonzaga1 Dockerfiles]$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
customimage         v1                  7af3fc119ae9        5 minutes ago       328MB
localimport         centos6             fbe1d2f83c6c        23 hours ago        203MB
httpd               latest              805130e51ae9        3 days ago          178MB
centos              6                   26cb1244b171        2 weeks ago         194MB
myrepo/mycentos     v2                  26cb1244b171        2 weeks ago         194MB
centos              latest              2d194b392dd1        2 weeks ago         195MB
hello-world         latest              f2a91732366c        4 months ago        1.85kB
hello-world         linux               f2a91732366c        4 months ago        1.85kB
```

#### New Dockerfile

```
# This is our first real Dockerfile
FROM centos:6
LABEL maintainer="andre.gonzaga@gmail.com"
RUN yum update -y && yum install httpd net-tools -y
RUN mkdir -p /run/httpd
RUN rm -rf /run/http/* /tmp/httpd*
CMD echo "Remember to check your container IP Address"
ENV ENVIRONMENT="production"
EXPOSE 80
ENTRYPOINT apachectl "-DFOREGROUND"
```
#### Building a new image

```
[user@andregonzaga1 Dockerfiles]$ docker build -t mywebserver:v1 .
```
```
[user@andregonzaga1 Dockerfiles]$ docker images | grep mywebserver
mywebserver         v1                  2213e36777f9        8 minutes ago       322MB
```

#### Starting new image as a container

```
[user@andregonzaga1 Dockerfiles]$ docker run -d --name testweb1 --rm mywebserver:v1
```

```
[user@andregonzaga1 Dockerfiles]$ docker ps 
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
cf4bbb85fe62        mywebserver:v1      "/bin/sh -c 'apachec…"   8 minutes ago       Up 8 minutes        80/tcp              testweb1
```

#### How to test apache running 

```
[user@andregonzaga1 Dockerfiles]$ docker inspect testweb1  | grep IPA
            "SecondaryIPAddresses": null,
            "IPAddress": "172.17.0.3",
                    "IPAMConfig": null,
                    "IPAddress": "172.17.0.3",
[user@andregonzaga1 Dockerfiles]$ elinks 172.17.0.3
```

#### How to check history and layers container 

```
[user@andregonzaga1 Dockerfiles]$ docker history mywebserver:v1
```

Andre Gonzaga - Test IBM.com

Andre Gonzaga - Test IBM.com - New line

Andre Gonzaga - Testing new https server

Let's Test Markdown

1. Test one with no space
2. Test one with no space


1. Test two with no space and two parag
 a. Test two
2. Test two with no space and two parag


1.    Test three with spaces
     a. Test three with spaces
2.    Test three with spaces

## Verification/Validation Steps

1. Reference the `Cloud Type` field, if it is **dedicated** then move to the escalation steps. Otherwise check the `Cloud Location` field on the console to identify the region impacted.

* us-south - **Dallas**
* ibm.env4     - **Dallas YS1 (Staging env)**

2. Reference the `Summary` field to identify if there is a provisioning issue or a consumption issue.

* If there is a provisioning issue the word **AppLaunche [Beta]** will be in the summary field. Continue to the next step.
* If there is a consumption issue the word **AppLaunch** will be in the summary field. Move to **step #9**

3. Check for any issue with the dependencies which might be causing the failure using the steps documented [here](https://github.ibm.com/bluemix-mobile-services/bms-ops-runbooks/wiki/1a5.-Dependency-Checks)

* If a dependencies is causing the failure and is not resolved in 30 move to the **Escalation steps** to inform the tribe. If the dependency is fixed within 30 minutes then continue with the next step.

4. Open the Estado url which matches the region which you identified in step 1.

   
# New Section

## Verification/Validation Steps

1.    Reference the `Cloud Type` field, if it is **dedicated** then move to the escalation steps. Otherwise check the `Cloud Location` field on the console to identify the region impacted.

    * us-south - **Dallas**
    * ibm.env4     - **Dallas YS1 (Staging env)**

2.    Reference the `Summary` field to identify if there is a provisioning issue or a consumption issue.

    * If there is a provisioning issue the word **AppLaunche [Beta]** will be in the summary field. Continue to the next step.
    * If there is a consumption issue the word **AppLaunch** will be in the summary field. Move to **step #9**

3.    Check for any issue with the dependencies which might be causing the failure using the steps documented [here](https://github.ibm.com/bluemix-mobile-services/bms-ops-runbooks/wiki/1a5.-Dependency-Checks)

    * If a dependencies is causing the failure and is not resolved in 30 move to the **Escalation steps** to inform the tribe. If the dependency is fixed within 30 minutes then continue with the next step.

4.    Open the Estado url which matches the region which you identified in step 1.




