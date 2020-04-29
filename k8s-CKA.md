
# K8s - CKA course

## Kube basic commands


Showing system pods

```
kubectl get pods -n kube-system
```


***


Showing api resources

```
kubectl api-resources
```

***

Showing api versions
```
kubectl api-versions
```

***

Showing all nodes in the cluster

```
kubectl get nodes
```

***

Showing all pods in the cluster
```
kubectl get pods
```

***

Showing all pods with more information
```
kubectl get pods -o wide
```
***

Showing all resources in the cluster
```
kubectl get all
```

Showing all resources in the namespace of the System
```
kubectl get all -n kube-system
```

Showing all resources in all namespaces
```
kubectl get all --all-namespaces
```

How to disable memory swap. Disabling the swap line.

```
free -m
vi /etc/fstab
```


Installing git vim and bash-completion
```
apt-get install git vim bash-completion
```

Getting cluster info
```
kubectl cluster-info
```

How to enable kubectl bash completion
```
vi ~/.bashrc
source <(kubectl completion bash)
```

Kubernetes config file
```
vi /etc/kubernetes/admin.conf
```
and Also

```
vi .kube/config
```
Showing configurations

```
kubectl config -h
kubectl config get-contexts
kubectl config get clusters
kubectl config get-clusters
kubectl config current-context
kubectl config vew
kubectl config view
kubectl get all
```




Uteis basic commands

```
kubectl auth can-i create deployments
kubectl auth can-i create deployments --as linda
kubectl auth can-i create deployments --namespace linda
kubectl api-resources
kubectl api-versions
curl https://localhost:8001/apis
kubectl explain events | less
kubectl explain pod
kubectl api-version
kubectl api-versions
kubectl cluster-info
kubect explain pod
kubectl explain pod
kubectl explain pod .spec
kubectl explain pod.spec
kubectl explain pod.spec.containers
kubectl explain pod.spec.containers |less
```


Creating busybox pod yaml file

```
vi busybox.yaml
root@andregonzaga1c:~# cat busybox.yaml
apiVersion: v1
kind: Pod
metadata:
  name: busybox2
  labels:
          app: busybox
spec:
      containers:
      - name: busy
        image: busybox
        command: ['sh', '-c',  'sleep 3600']
      - name: nginx
        image: nginx

```



Creating busybox pod

```
kubectl create -f busybox.yaml
kubectl get pods
kubectl get pod busybox2
kubectl get pod all
```





Connecting with API with curl using proxy
```
kubectl proxy --port=8001 &
curl http://localhost:8001/version
curl http://localhost:8001/api/v1/namespaces/default/pods
curl http://localhost:8001/api/v1/namespaces/default/pods |less
curl http://localhost:8001/api/v1/namespaces/default/pods/busybox2
```
