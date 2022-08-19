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
- Kube proxy is the other kube resource required to run on every worker


## Master node

- It runs the API server for the kube cluster
- Scheduler is another Kube resource present on master
- Controller manager is responsible to check from time to time if any pod has died and tries recover the cluster state asap, CM send request to scheduler who check the availiabilty to spin up a pod on free worker node 
- ETCD is responsible for store all the configuration of the cluster.
- Usually master may have at least two master node on your cluster




## Minikube

Follow this process to install minikube on your laptop:
https://minikube.sigs.k8s.io/docs/start/



After installation we can check kubectl command

```
deguto@degutos:~$ kubectl get nodes
NAME       STATUS   ROLES           AGE     VERSION
minikube   Ready    control-plane   8m14s   v1.24.3
```


Check Kubectl version

```
deguto@degutos:~/git/wikis.wiki$ kubectl version
WARNING: This version information is deprecated and will be replaced with the output from kubectl version --short.  Use --output=yaml|json to get the full version.
Client Version: version.Info{Major:"1", Minor:"24", GitVersion:"v1.24.3", GitCommit:"aef86a93758dc3cb2c658dd9657ab4ad4afc21cb", GitTreeState:"clean", BuildDate:"2022-07-13T14:30:46Z", GoVersion:"go1.18.3", Compiler:"gc", Platform:"linux/amd64"}
Kustomize Version: v4.5.4
Server Version: version.Info{Major:"1", Minor:"24", GitVersion:"v1.24.3", GitCommit:"aef86a93758dc3cb2c658dd9657ab4ad4afc21cb", GitTreeState:"clean", BuildDate:"2022-07-13T14:23:26Z", GoVersion:"go1.18.3", Compiler:"gc", Platform:"linux/amd64"}
```


## Basic kubectl commands


List nodes

```
deguto@degutos:~/git/wikis.wiki$ kubectl get no
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   15m   v1.24.3
```

List Services

```
deguto@degutos:~/git/wikis.wiki$ kubectl get services
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   16m
```

### Creating our first deployment

```
deguto@degutos:~/git/wikis.wiki$ kubectl create deployment nginx-deployment --image=nginx
deployment.apps/nginx-deployment created

deguto@degutos:~/git/wikis.wiki$ kubectl get deployment
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   1/1     1            1           23s

deguto@degutos:~/git/wikis.wiki$ kubectl get po
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-85c6d5f6dd-zpzhp   1/1     Running   0          30s
```

Now we can list all the resources in the cluster

```
deguto@degutos:~/git/wikis.wiki$ kubectl get all
NAME                                    READY   STATUS    RESTARTS   AGE
pod/nginx-deployment-85c6d5f6dd-zpzhp   1/1     Running   0          2m4s

NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   20m

NAME                               READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nginx-deployment   1/1     1            1           2m4s

NAME                                          DESIRED   CURRENT   READY   AGE
replicaset.apps/nginx-deployment-85c6d5f6dd   1         1         1       2m4s
```

As we can see we have a resource called replicaset

```
deguto@degutos:~/git/wikis.wiki$ kubectl get replicaset
NAME                          DESIRED   CURRENT   READY   AGE
nginx-deployment-85c6d5f6dd   1         1         1       4m3s
```

Replica set is created automatically when we create a deployment. Replicaset has a function of monitor the amount of replicas and spin up a new pod when it dies

Lets edit our deployment recently created

```
deguto@degutos:~/git/wikis.wiki$ kubectl edit deployment nginx-deployment
deployment.apps/nginx-deployment edited
```

In the above example we set nginx image to 1.22

```
deguto@degutos:~/git/wikis.wiki$ kubectl describe deployment nginx-deployment
Name:                   nginx-deployment
Namespace:              default
CreationTimestamp:      Sat, 13 Aug 2022 19:43:25 +0100
Labels:                 app=nginx-deployment
Annotations:            deployment.kubernetes.io/revision: 2
Selector:               app=nginx-deployment
Replicas:               1 desired | 1 updated | 1 total | 1 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=nginx-deployment
  Containers:
   nginx:
    Image:        nginx:1.22
    Port:         <none>
    Host Port:    <none>
    Environment:  <none>
    Mounts:       <none>
  Volumes:        <none>
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Available      True    MinimumReplicasAvailable
  Progressing    True    NewReplicaSetAvailable
OldReplicaSets:  <none>
NewReplicaSet:   nginx-deployment-fd8cdd6ff (1/1 replicas created)
Events:
  Type    Reason             Age   From                   Message
  ----    ------             ----  ----                   -------
  Normal  ScalingReplicaSet  22m   deployment-controller  Scaled up replica set nginx-deployment-85c6d5f6dd to 1
  Normal  ScalingReplicaSet  82s   deployment-controller  Scaled up replica set nginx-deployment-fd8cdd6ff to 1
  Normal  ScalingReplicaSet  69s   deployment-controller  Scaled down replica set nginx-deployment-85c6d5f6dd to 0
  ```

Lets list our pod and see it was recently recreated

```
deguto@degutos:~/git/wikis.wiki$ kubectl get po
NAME                               READY   STATUS    RESTARTS   AGE
nginx-deployment-fd8cdd6ff-592g5   1/1     Running   0          3m3s
```

As we see the replicaset was created another one, and the old one has number of 0

```
deguto@degutos:~/git/wikis.wiki$ kubectl get replicaset
NAME                          DESIRED   CURRENT   READY   AGE
nginx-deployment-85c6d5f6dd   0         0         0       25m
nginx-deployment-fd8cdd6ff    1         1         1       4m34s
```

### Checking logs

```
deguto@degutos:~/git/wikis.wiki$ kubectl logs nginx-deployment-fd8cdd6ff-592g5
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
2022/08/13 19:05:00 [notice] 1#1: using the "epoll" event method
2022/08/13 19:05:00 [notice] 1#1: nginx/1.22.0
2022/08/13 19:05:00 [notice] 1#1: built by gcc 10.2.1 20210110 (Debian 10.2.1-6) 
2022/08/13 19:05:00 [notice] 1#1: OS: Linux 5.10.57
2022/08/13 19:05:00 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1048576:1048576
2022/08/13 19:05:00 [notice] 1#1: start worker processes
2022/08/13 19:05:00 [notice] 1#1: start worker process 31
```


### Accessing inside of a pod/container

```
deguto@degutos:~/git/wikis.wiki$ kubectl exec -it nginx-deployment-fd8cdd6ff-592g5 -- /bin/bash
root@nginx-deployment-fd8cdd6ff-592g5:/# 
```

lets created another pod

```
deguto@degutos:~/git/wikis.wiki$ kubectl create deployment mongo-depl --image=mongo
deployment.apps/mongo-depl created
```

lets confirming the new pod is running 

```
deguto@degutos:~/git/wikis.wiki$ kubectl get po
NAME                               READY   STATUS    RESTARTS   AGE
mongo-depl-85dcbc595b-869q7        1/1     Running   0          56s
nginx-deployment-fd8cdd6ff-592g5   1/1     Running   0          22m
```

let's get into the new pod also

```
deguto@degutos:~/git/wikis.wiki$ kubectl exec -it mongo-depl-85dcbc595b-869q7 -- bin/bash
root@mongo-depl-85dcbc595b-869q7:/# 
```

### Deleting a Deployment

```
deguto@degutos:~/git/wikis.wiki$ kubectl delete deployment mongo-depl
deployment.apps "mongo-depl" deleted


deguto@degutos:~/git/wikis.wiki$ kubectl get deployment
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   1/1     1            1           48m
```

and also

```
deguto@degutos:~/git/wikis.wiki$ kubectl delete deployment nginx-deployment
deployment.apps "nginx-deployment" deleted
```


### Creating a deployment yaml file


Lets check the yaml content 

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.16
        ports:
        - containerPort: 8080
```


Lets run the apply command

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml$ kubectl apply -f nginx-deployment.yaml 
deployment.apps/nginx-deployment created
```

Lets display the pod recently created

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml$ kubectl get pods
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-6986574f5f-lhcdf   1/1     Running   0          117s
nginx-deployment-6986574f5f-z6pff   1/1     Running   0          117s
```


### Creating a deployment and service

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml$ cat nginx-service.yaml apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080

```

Lets now create the deployment and the service

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml$ kubectl apply -f nginx-deployment.yaml 
deployment.apps/nginx-deployment created


deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml$ kubectl apply -f nginx-service.yaml 
service/nginx-service created
```

Lets check what we have just created

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml$ kubectl get po
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-6986574f5f-dc4pm   1/1     Running   0          67s
nginx-deployment-6986574f5f-pp798   1/1     Running   0          67s
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml$ kubectl get service
NAME            TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
kubernetes      ClusterIP   10.96.0.1      <none>        443/TCP   115m
nginx-service   ClusterIP   10.101.36.55   <none>        80/TCP    60s
```

Lets see what the service has

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml$ kubectl describe service nginx-service
Name:              nginx-service
Namespace:         default
Labels:            <none>
Annotations:       <none>
Selector:          app=nginx
Type:              ClusterIP
IP Family Policy:  SingleStack
IP Families:       IPv4
IP:                10.101.36.55
IPs:               10.101.36.55
Port:              <unset>  80/TCP
TargetPort:        8080/TCP
Endpoints:         172.17.0.5:8080,172.17.0.6:8080
Session Affinity:  None
Events:            <none>
```

Realize that we have two endpoints which are our pods IP 

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml$ kubectl get po -o wide NAME                                READY   STATUS    RESTARTS   AGE     IP           NODE       NOMINATED NODE   READINESS GATES
nginx-deployment-6986574f5f-dc4pm   1/1     Running   0          3m23s   172.17.0.6   minikube   <none>           <none>
nginx-deployment-6986574f5f-pp798   1/1     Running   0          3m23s   172.17.0.5   minikube   <none>           <none>
```



Lets create our yaml file from the deployment that already exists

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml$ kubectl get deployment nginx-deployment -o yaml > nginx-deployment-result.yaml
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml$ ls
nginx-deployment-result.yaml  nginx-deployment.yaml  nginx-service.yaml
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml$ cat nginx-deployment-result.yaml 
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "1"
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"labels":{"app":"nginx"},"name":"nginx-deployment","namespace":"default"},"spec":{"replicas":2,"selector":{"matchLabels":{"app":"nginx"}},"template":{"metadata":{"labels":{"app":"nginx"}},"spec":{"containers":[{"image":"nginx:1.16","name":"nginx","ports":[{"containerPort":8080}]}]}}}}
  creationTimestamp: "2022-08-13T20:19:13Z"
  generation: 1
  labels:
    app: nginx
  name: nginx-deployment
  namespace: default
  resourceVersion: "5369"
  uid: f09ae13f-a99c-4166-89cf-44a867844d1d
spec:
  progressDeadlineSeconds: 600
  replicas: 2
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      app: nginx
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: nginx
    spec:
      containers:
      - image: nginx:1.16
        imagePullPolicy: IfNotPresent
        name: nginx
        ports:
        - containerPort: 8080
          protocol: TCP
        resources: {}
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      terminationGracePeriodSeconds: 30
status:
  availableReplicas: 2
  conditions:
  - lastTransitionTime: "2022-08-13T20:19:18Z"
    lastUpdateTime: "2022-08-13T20:19:18Z"
    message: Deployment has minimum availability.
    reason: MinimumReplicasAvailable
    status: "True"
    type: Available
  - lastTransitionTime: "2022-08-13T20:19:13Z"
    lastUpdateTime: "2022-08-13T20:19:18Z"
    message: ReplicaSet "nginx-deployment-6986574f5f" has successfully progressed.
    reason: NewReplicaSetAvailable
    status: "True"
    type: Progressing
  observedGeneration: 1
  readyReplicas: 2
  replicas: 2
  updatedReplicas: 2
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml$ 
```

Next step is the Lab with mongo-express and mongodb on video 1:16:27




# Lab Demo Project - MongoDB and MongoExpress

In this scenario we will create two deployments for mongodb and mongoexpress application to connect to mongodb. 

We will use Secrets and ConfigMap to store DB user and password and also DB URL

### Creating secret 

To create a secret we need to base64 encode with the following command:

```
deguto@degutos:~/git/wikis.wiki$ echo -n 'username' | base64
dXNlcm5hbWU=
deguto@degutos:~/git/wikis.wiki$ echo -n 'password' | base64
cGFzc3dvcmQ=
deguto@degutos:~/git/wikis.wiki$ 
```

Then we create our secret file with those secret base64 encoded word 

```
apiVersion: v1
kind: Secret
metadata:
    name: mongodb-secret
type: Opaque
data:
    mongo-root-username: dXNlcm5hbWU=
    mongo-root-password: cGFzc3dvcmQ=
```




Then we should run the kubectl apply command to get the secret created before we create the proper deployment. 

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml/demo-lab-proj$ kubectl apply -f mongo-secret.yaml 
secret/mongodb-secret created
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml/demo-lab-proj$ kubectl get secret
NAME             TYPE     DATA   AGE
mongodb-secret   Opaque   2      10s
```


Now we create our mongodb deployment file

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongodb-deployment
  labels:
    app: mongodb
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongodb
  template:
    metadata:
      labels:
        app: mongodb
    spec:
      containers:
      - name: mongodb
        image: mongo
        ports:
        - containerPort: 27017
        env:
        - name: MONGO_INITDB_ROOT_USERNAME
          valueFrom:
            secretKeyRef:
              name: mongodb-secret
              key: mongo-root-username 
        - name: MONGO_INITDB_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mongodb-secret
              key: mongo-root-password 
```


We save the yaml file and then we run the apply

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml/demo-lab-proj$ kubectl apply -f mongodb.yaml 
deployment.apps/mongodb-deployment created
```

Now we check all resources created

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml/demo-lab-proj$ kubectl get all
NAME                                      READY   STATUS    RESTARTS   AGE
pod/mongodb-deployment-67dcfb9c9f-5d557   1/1     Running   0          8m13s

NAME                    TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
service/kubernetes      ClusterIP   10.96.0.1      <none>        443/TCP   47h
service/nginx-service   ClusterIP   10.101.36.55   <none>        80/TCP    45h

NAME                                 READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/mongodb-deployment   1/1     1            1           8m13s

NAME                                            DESIRED   CURRENT   READY   AGE
replicaset.apps/mongodb-deployment-67dcfb9c9f   1         1         1       8m13s
```


Now we can create the mongodb service in the same yaml file we run 

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongodb-deployment
  labels:
    app: mongodb
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongodb
  template:
    metadata:
      labels:
        app: mongodb
    spec:
      containers:
      - name: mongodb
        image: mongo
        ports:
        - containerPort: 27017
        env:
        - name: MONGO_INITDB_ROOT_USERNAME
          valueFrom:
            secretKeyRef:
              name: mongodb-secret
              key: mongo-root-username
        - name: MONGO_INITDB_ROOT_PASSWORD
          valueFrom: 
            secretKeyRef:
              name: mongodb-secret
              key: mongo-root-password
---
apiVersion: v1
kind: Service
metadata:
  name: mongodb-service
spec:
  selector:
    app: mongodb
  ports:
    - protocol: TCP
      port: 27017
      targetPort: 27017

```


Now we run the apply command again 

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml/demo-lab-proj$ kubectl apply -f mongodb.yaml 
deployment.apps/mongodb-deployment unchanged
service/mongodb-service created
```

Now we check if the service is running 

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml/demo-lab-proj$ kubectl get service
NAME              TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)     AGE
kubernetes        ClusterIP   10.96.0.1       <none>        443/TCP     47h
mongodb-service   ClusterIP   10.101.52.186   <none>        27017/TCP   8m45s
```

Lets check now the service endpoint and the pod IP

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml/demo-lab-proj$ kubectl describe svc mongodb-service | grep Endpoint
Endpoints:         172.17.0.7:27017
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml/demo-lab-proj$ kubectl get pods mongodb-deployment-67dcfb9c9f-5d557  -o wide
NAME                                  READY   STATUS    RESTARTS   AGE   IP           NODE       NOMINATED NODE   READINESS GATES
mongodb-deployment-67dcfb9c9f-5d557   1/1     Running   0          26m   172.17.0.7   minikube   <none>           <none>
```


## Creating our ConfigMap

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: mongodb-configmap
data:
  database_url: mongodb-service
```

Now we run the apply to create the configmap

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml/demo-lab-proj$ kubectl apply -f mongodb-configmap.yaml 
configmap/mongodb-configmap created
```

## Mongo Express

Once we created the configmap with variables now we can create our mongo-express deployment

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongo-express
  labels:
    app: mongo-express
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongo-express
  template:
    metadata:
      labels:
        app: mongo-express
    spec:
      containers:
      - name: mongo-express
        image: mongo-express
        ports:
        - containerPort: 8081
        env:
        - name: ME_CONFIG_MONGODB_ADMINUSERNAME 
          valueFrom:
            secretKeyRef:
              name: mongodb-secret
              key: mongo-root-username 
        - name: ME_CONFIG_MONGODB_ADMINPASSWORD
          valueFrom:
            secretKeyRef:
              name: mongodb-secret
              key: mongo-root-password
        - name: ME_CONFIG_MONGODB_SERVER
          valueFrom:
            configMapKeyRef:
              name: mongodb-configmap
              key: mongo_url 

```

Lets create now our mongo-express

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml/demo-lab-proj$ kubectl apply -f mongo-express.yaml 
deployment.apps/mongo-express created
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml/demo-lab-proj$ 
```

Now we inspect the all the resources

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml/demo-lab-proj$ kubectl get all
NAME                                      READY   STATUS    RESTARTS   AGE
pod/mongo-express-98c6ff4b4-9947z         1/1     Running   0          10s
pod/mongodb-deployment-67dcfb9c9f-5d557   1/1     Running   0          113m

NAME                      TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)     AGE
service/kubernetes        ClusterIP   10.96.0.1       <none>        443/TCP     2d1h
service/mongodb-service   ClusterIP   10.101.52.186   <none>        27017/TCP   98m

NAME                                 READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/mongo-express        1/1     1            1           3m42s
deployment.apps/mongodb-deployment   1/1     1            1           113m

NAME                                            DESIRED   CURRENT   READY   AGE
replicaset.apps/mongo-express-56c9c4f6f7        0         0         0       3m42s
replicaset.apps/mongo-express-98c6ff4b4         1         1         1       11s
replicaset.apps/mongodb-deployment-67dcfb9c9f   1         1         1       113m
```

Now we create the service for mongo-express pod

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongo-express
  labels:
    app: mongo-express
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongo-express
  template:
    metadata:
      labels:
        app: mongo-express
    spec:
      containers:
      - name: mongo-express
        image: mongo-express
        ports:
        - containerPort: 8081
        env:
        - name: ME_CONFIG_MONGODB_ADMINUSERNAME 
          valueFrom:
            secretKeyRef:
              name: mongodb-secret
              key: mongo-root-username 
        - name: ME_CONFIG_MONGODB_ADMINPASSWORD
          valueFrom:
            secretKeyRef:
              name: mongodb-secret
              key: mongo-root-password
        - name: ME_CONFIG_MONGODB_SERVER
          valueFrom:
            configMapKeyRef:
              name: mongodb-configmap
              key: database_url

---
apiVersion: v1
kind: Service
metadata:
  name: mongo-express-service
spec:
  selector:
    app: mongo-express
  type: LoadBalancer  
  ports:
    - protocol: TCP
      port: 8081
      targetPort: 8081
      nodePort: 30000
```





deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml/demo-lab-proj$ kubectl apply -f mongodb.yaml 
deployment.apps/mongodb-deployment configured
service/mongodb-service unchanged



## Creating service for minikube

Realize that after creating our service for mongo express we have External-ip as pending

  ```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml/demo-lab-proj$ kubectl get service
NAME                    TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
kubernetes              ClusterIP      10.96.0.1       <none>        443/TCP          3d1h
mongo-express-service   LoadBalancer   10.108.29.225   <pending>     8081:30000/TCP   90m
mongodb-service         ClusterIP      10.101.52.186   <none>        27017/TCP        26h
```


Now we create the minikube service that will be enabling the service outside of the minikube application

```
deguto@degutos:~/git/wikis.wiki/k8s-beginer-yaml/demo-lab-proj$ minikube service mongo-express-service
|-----------|-----------------------|-------------|-----------------------------|
| NAMESPACE |         NAME          | TARGET PORT |             URL             |
|-----------|-----------------------|-------------|-----------------------------|
| default   | mongo-express-service |        8081 | http://192.168.39.168:30000 |
|-----------|-----------------------|-------------|-----------------------------|
🎉  Opening service default/mongo-express-service in default browser...
```

Note: using  image: mongo:3.6.20



# Namespaces

- Organise resources in namespaces
- Virtual cluster inside of a cluster
- 4 Namespaces per Default


```
degutos@pop-os:~/git/wikis.wiki$ kubectl get ns
NAME              STATUS   AGE
default           Active   22h
kube-node-lease   Active   22h
kube-public       Active   22h
kube-system       Active   22h
```


- Most of resources can not be accessed from another namespace. Each NS must have its own ConfigMap and Secret.
- If you have ConfigMap in NS-1 appointing to a resource you can not use this ConfigMap in NS-2 which will need to have its own ConfigMap
- Some resources can NOT be created within a Namespace. Ex. Volume and Node they are out of the Namespace


## Namespace use cases

1. Structure your components like separating DEV, Test, Staging, Production, Database, monitoring, Elastic Stack, Nginx-ingress ...

2. Avoid conflicts between teams, imagine two teams decide create two different deployments with the same name my-app deployment. Once resource will destroy the other one.

3. Share services between different environments. Ex. when we have staging and production namespace, we could also have Elastic Stack and Nginx-ingress namespaces. We could also use Production Blue and Production green, two levels of maturety for production

4. Access and Resource Limition. We can give access to a team to access only on namespace. We can also limit cpu, ram storage per NS


## Creating a namespace

```
degutos@pop-os:~/git/wikis.wiki$ kubectl create ns my-namespace
namespace/my-namespace created

degutos@pop-os:~/git/wikis.wiki$ kubectl get ns
NAME              STATUS   AGE
default           Active   22h
kube-node-lease   Active   22h
kube-public       Active   22h
kube-system       Active   22h
my-namespace      Active   5s
```


# Ingress 


Ingress is another layer to expose our service outside. 
External service expose our service through external IP and port over 30000, but to a end product this is not what we want. We want to have some domain name and https secure protocol. For that we can use Ingress 

Ingress will receive customer request (from outside world) and send the request to the our `INTERNAL` service exposed for the pod. Eventually the external service will send the request to the pod internally

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: name
  annotations:
    kubernetes.io/ingress.class: "nginx"
spec:
  rules:
    - host: app.com
      http:
        paths:
          - path: /
            backend:
              serviceName: my-service
              servicePort: 8080

```

## Ingress Controller 

- Ingress controller is a pod or group of pods to 
- evaluate all the rules, 
- manage redirections
- Entrypoint to cluster
- Many options of third-party implementaions 
- k8s Nginx Ingress Controller - kube solution for ingress controller


### LoadBalancer

There are many different ways of configure our ingress. Most of Cloud provider will provide you an external LoadBalancer as an external entry point which will receive the external requests and forward to Ingress Controller to apply and evaluate all the rules
If you are configuring your cluster manually with a baremetal, you will need to provide a solution of LoadBalancer on your own.


### Installing ingress controller on Minikube

```
$ minikube addons enable ingress
```

Lets create our namespace

```
egutos@pop-os:~/git/wikis.wiki$ kubectl create ns kubernetes-dashboard
namespace/kubernetes-dashboard created
```


