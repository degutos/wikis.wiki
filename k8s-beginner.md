# Ck8 beginner

This is a training I am doing on the youtube on https://www.youtube.com/watch?v=X48VuDVv0do with [TechWorld with Nana](https://www.youtube.com/c/TechWorldwithNana) 





## Pod

- Smallest unit of k8s
- Abstraction over container 
- Usually 1 application per pod but there will be cases with more containers inside of pod
- Each pod gets it own IP address
- Pods die all the time and are recreated 


## Service

- Permanent IP address per each pod/service
- Lifecycle of pod and service not connected 
- External service will allow you to provide your appplication available outside like web application
- Internal service is useable when you don't want your pod open to the world like your database, in this case we can use internal service which will allow the pod to be visible only internally to the application for example and not open to the world.


## Ingress

- Similar to Service but the request goes to the ingress and then it forwards to the service

## ConfigMap

- Used to manager the main system variables like dabase endpoint address, database user connection.

## Secret

- It is not recommended that we use password into ConfigMap files since this file will store in plain text, then we should use Secrets which uses base64 encoded

## Volumes

- If the database pod dies your data will be gone. We can use vomumes to turn data persistent.
- It can be a volume local on the host or remote in another host or even on the cloud.
- k8s doesn't manage data persistence 

## Deployment

- Imagine if you application dies, you will have a downtime. 
- Deployment can garantee that we have another similar pod running
- Service has two advantages: permanent IP and LoadBalancer 
- We usually don't create pods, we create deployments and specify how many instances of pod we want running. 
- We can also scale up and scale down the amount of instances of pod runing 
- Deployments are not usufull for dbases since we don't want 02 instances of db running same database and having inconsitency between those

## Statefulset for stateful databases or stateful apps 

- It is another kube component the allow us to work with more than one intance of database. We can not use deployment for database pods 
- It allows you to replicate your instance, scale up and down but also to sincronize data between those instances
- It is not easy as deployment. Sometimes we recomend to use DB outside of kubernetes cluster 


## Worker node 

- Each worker node runs many pods
- Every worker node has a container runtime installed on it 
- Kubelet interacts with both, container and node