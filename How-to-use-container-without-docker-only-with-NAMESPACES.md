# How to use container without docker only with NAMESPACES


### Update your debian package

```
$ apt-get update
```

### Install debootstrap to download the debian flavour 

```
apt-get install debootstrap -y
```


#### Download debian stable and mount in /mnt/debian

```
debootstrap stable /mnt/debian http://deb.debian.org/debian/
```



# Create the container isolated using unshare and chroot

```
$ unshare --mount --uts --ipc --net --pid --fork --user --map-root-user chroot /mnt/debian /bin/bash
```

## Container Isolated area 

```
root@linuxtips-server:/# ps -ef
Error, do this: mount -t proc proc /proc


root@linuxtips-server:/# mount -t proc proc /proc
root@linuxtips-server:/# 



root@linuxtips-server:/# ps -ef
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 09:27 ?        00:00:00 /bin/bash
root           4       1  0 09:28 ?        00:00:00 ps -ef
root@linuxtips-server:/# 
```

