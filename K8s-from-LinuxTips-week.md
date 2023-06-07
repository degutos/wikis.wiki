# K8s from LinuxTips week

This content is based on YouTube video by LinuxTips Kubernetes week

### Installing kubectl 

```
curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl

chmod +x ./kubectl

sudo mv ./kubectl /usr/local/bin/kubectl

kubectl version --client
```

### Autocomplete 

#### on Bash

```
source <(kubectl completion bash) # configura o autocomplete na sua sessão atual (antes, certifique-se de ter instalado o pacote bash-completion).

echo "source <(kubectl completion bash)" >> ~/.bashrc # add autocomplete permanentemente ao seu shell.
```

#### on ZSH:

```
source <(kubectl completion zsh)

echo "[[ $commands[kubectl] ]] && source <(kubectl completion zsh)"
```

### Alias

```
alias k=kubectl

complete -F __start_kubectl k
```

### Checking docker

Lets make sure we have the docker installed

```
[root@vsi-andre-rocky-eu-de ~]# docker -v
Docker version 24.0.2, build cb74dfc
```

#### Installing docker

```
# curl -fsSL https://get.docker.com | bash
```

#### Installing docker on Rocky Linux 

```
# dnf check-update
# sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
# dnf install docker-ce docker-ce-cli containerd.io
# sudo systemctl start docker
# systemct# systemctl enable docker
# docker ps
```

#### Enabling docker for normal users

```
$ sudo usermod -aG docker [USER]
```


### Let's be kind, installing and creating a cluster

```
# curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.14.0/kind-linux-amd64

# chmod +x ./kind

# sudo mv ./kind /usr/local/bin/kind

# kind create cluster

```

#### Creating a cluster with different name

```
[root@vsi-andre-rocky-eu-de ~]# kind create cluster --name andre
Creating cluster "andre" ...
 ✓ Ensuring node image (kindest/node:v1.24.0) 🖼
 ✓ Preparing nodes 📦
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing CNI 🔌
 ✓ Installing StorageClass 💾
Set kubectl context to "kind-andre"
You can now use your cluster with:

kubectl cluster-info --context kind-andre

Not sure what to do next? 😅  Check out https://kind.sigs.k8s.io/docs/user/quick-start/
```


Lets check cluster



```
[root@vsi-andre-rocky-eu-de ~]# kubectl config get-contexts
CURRENT   NAME         CLUSTER      AUTHINFO     NAMESPACE
*         kind-andre   kind-andre   kind-andre
          kind-kind    kind-kind    kind-kind
```

```
[root@vsi-andre-rocky-eu-de ~]# k config use-context kind-kind
Switched to context "kind-kind".

[root@vsi-andre-rocky-eu-de ~]# k config current-context
kind-kind
```


```
[root@vsi-andre-rocky-eu-de ~]# k config get-contexts
CURRENT   NAME         CLUSTER      AUTHINFO     NAMESPACE
          kind-andre   kind-andre   kind-andre
*         kind-kind    kind-kind    kind-kind
```

```
[root@vsi-andre-rocky-eu-de ~]# k config use-context kind-andre
Switched to context "kind-andre".
```

```
[root@vsi-andre-rocky-eu-de ~]# k config get-contexts
CURRENT   NAME         CLUSTER      AUTHINFO     NAMESPACE
*         kind-andre   kind-andre   kind-andre
          kind-kind    kind-kind    kind-kind
```



#### Getting current context cluster

```
# kubectl config current-context
kind-kind
```

```
[root@vsi-andre-rocky-eu-de ~]# kind get clusters
andre
kind
```

#### Deleting a cluster


```
[root@vsi-andre-rocky-eu-de ~]# kind delete clusters andre
Deleted clusters: ["andre"]
[root@vsi-andre-rocky-eu-de ~]# k config get-contexts
CURRENT   NAME        CLUSTER     AUTHINFO    NAMESPACE
          kind-kind   kind-kind   kind-kind
```

```
[root@vsi-andre-rocky-eu-de ~]# k config use-context kind-kind
Switched to context "kind-kind".
```

```
[root@vsi-andre-rocky-eu-de ~]# k config current-context
kind-kind
```




#### Creating a cluster with 03 nodes


```
[root@vsi-andre-rocky-eu-de ~]# cat << EOF > kind-3nodes.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
   - role: control-plane
   - role: worker
   - role: worker
EOF
```

```
[root@vsi-andre-rocky-eu-de ~]# ll
total 4
-rw-------. 1 root root 114 Jun  7 20:20 kind-3nodes.yaml
```

```
[root@vsi-andre-rocky-eu-de ~]# kind create cluster --name andre-multinodes --config kind-3nodes.yaml
Creating cluster "andre-multinodes" ...
 ✓ Ensuring node image (kindest/node:v1.24.0) 🖼
 ✓ Preparing nodes 📦 📦 📦
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing CNI 🔌
 ✓ Installing StorageClass 💾
 ✓ Joining worker nodes 🚜
Set kubectl context to "kind-andre-multinodes"
You can now use your cluster with:

kubectl cluster-info --context kind-andre-multinodes

Have a question, bug, or feature request? Let us know! https://kind.sigs.k8s.io/#community 🙂
```

```
[root@vsi-andre-rocky-eu-de ~]# k config current-context
kind-andre-multinodes
```

```
[root@vsi-andre-rocky-eu-de ~]# k get no
NAME                             STATUS   ROLES           AGE    VERSION
andre-multinodes-control-plane   Ready    control-plane   2m6s   v1.24.0
andre-multinodes-worker          Ready    <none>          94s    v1.24.0
andre-multinodes-worker2         Ready    <none>          94s    v1.24.0
```






### Kubectl commands

#### Kubectl nodes

```
[root@vsi-andre-rocky-eu-de ~]# kubectl get no
NAME                 STATUS   ROLES           AGE    VERSION
kind-control-plane   Ready    control-plane   168m   v1.24.0
```

#### Checking pods

```
[root@vsi-andre-rocky-eu-de ~]# k get pods -A
NAMESPACE            NAME                                          READY   STATUS    RESTARTS   AGE
kube-system          coredns-6d4b75cb6d-8fnl5                      1/1     Running   0          11m
kube-system          coredns-6d4b75cb6d-9t824                      1/1     Running   0          11m
kube-system          etcd-andre-control-plane                      1/1     Running   0          11m
kube-system          kindnet-cncxt                                 1/1     Running   0          11m
kube-system          kube-apiserver-andre-control-plane            1/1     Running   0          11m
kube-system          kube-controller-manager-andre-control-plane   1/1     Running   0          11m
kube-system          kube-proxy-xkx8g                              1/1     Running   0          11m
kube-system          kube-scheduler-andre-control-plane            1/1     Running   0          11m
local-path-storage   local-path-provisioner-9cd9bd544-r7gzr        1/1     Running   0          11m
```

### Creating a NGINX pod

```
[root@vsi-andre-rocky-eu-de ~]# kubectl run nginx --image nginx
pod/nginx created
[root@vsi-andre-rocky-eu-de ~]#

[root@vsi-andre-rocky-eu-de ~]# k get pods
NAME    READY   STATUS    RESTARTS   AGE
nginx   1/1     Running   0          8s
```

#### Describing pods

```
[root@vsi-andre-rocky-eu-de ~]# k describe po nginx
Name:             nginx
Namespace:        default
Priority:         0
Service Account:  default
Node:             andre-multinodes-worker/172.18.0.3
Start Time:       Wed, 07 Jun 2023 20:29:35 +0000
Labels:           run=nginx
Annotations:      <none>
Status:           Running
IP:               10.244.2.2
IPs:
  IP:  10.244.2.2
Containers:
  nginx:
    Container ID:   containerd://1edcd9ef43892b20e33b47b15036a684b4b708b3e09c9d6806bae1e44524d1d1
    Image:          nginx
    Image ID:       docker.io/library/nginx@sha256:af296b188c7b7df99ba960ca614439c99cb7cf252ed7bbc23e90cfda59092305
    Port:           <none>
    Host Port:      <none>
    State:          Running
      Started:      Wed, 07 Jun 2023 20:29:40 +0000
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-9d82w (ro)
Conditions:
  Type              Status
  Initialized       True
  Ready             True
  ContainersReady   True
  PodScheduled      True
Volumes:
  kube-api-access-9d82w:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type    Reason     Age    From               Message
  ----    ------     ----   ----               -------
  Normal  Scheduled  3m11s  default-scheduler  Successfully assigned default/nginx to andre-multinodes-worker
  Normal  Pulling    3m11s  kubelet            Pulling image "nginx"
  Normal  Pulled     3m6s   kubelet            Successfully pulled image "nginx" in 5.0419732s
  Normal  Created    3m6s   kubelet            Created container nginx
  Normal  Started    3m6s   kubelet            Started container nginx
  ```


### Connecting within the container

```
[root@vsi-andre-rocky-eu-de ~]# k exec -it nginx -- bash
root@nginx:/#
```

```
root@nginx:/usr/share/nginx/html# echo ANDRE > index.html
root@nginx:/usr/share/nginx/html#
```

```
root@nginx:/usr/share/nginx/html# cat index.html
ANDRE
```

```
root@nginx:/usr/share/nginx/html# curl localhost
ANDRE
```



