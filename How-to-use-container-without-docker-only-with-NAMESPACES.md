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


