# General Essential Tips 

## fpaste

- Copy some content from your Linux terminal and paste it into a the web for sharing purpose. This is a tool for fedora and centos family

```
[root@fedora36-template ~]# df -h | fpaste
Uploading (0.6KiB)...
https://paste.centos.org/view/0a2cfa51
```

The content will be available in that URL https://paste.centos.org/view/0a2cfa51


```
[root@fedora36-template ~]# top -b -n1 | fpaste
Uploading (12.6KiB)...
https://paste.centos.org/view/2389a47d
```

The content will be available for 24 hours as default

_Check for `$ man fpaste` for more options_


***



## Using wl-copy and wl-paste


```
[root@fedora36-template ~]# sudo dnf install wl-clipboard

$ cat /etc/hosts | wl-copy

$ wl-paste 
This will paste whatever content is in the CLIPBOARD
```




# How to create a variable array and iterate through it

```
➜  ~ ARRAY=(HOST1 HOST2 HOST3 HOST4 HOST5)

➜  ~ for i in "${ARRAY[@]}" ; do echo "$i" ; done
HOST1
HOST2
HOST3
HOST4
HOST5
```




# How to change your bash prompt color to green

```
export PS1="\[\e[32;40m\][\u@\h \W]\$\[\e[0m\] "
```

We can also add this line to $HOME/.bashrc file

```
[root@vsi-andre-rocky-eu-de ~]$ cat ~/.bashrc | grep PS1
PS1="\[\e[32;40m\][\u@\h \W]\$\[\e[0m\] "
```

# How to know the host ip when you don't have ifconfig nor ip a commands

```
$ cat /proc/net/fib_trie | grep "|--"   | egrep -v "0.0.0.0| 127."
```

OR (with luck)

```
$ hostname -i
```

 




