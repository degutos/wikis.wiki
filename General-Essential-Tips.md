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

# Awk

Show specific columns from a file with awk and add content

```
$ awk -F  ":" '{print "O usuario "  $1 "tem o diretorio " $6}' /etc/passwd 
```



# Using cut sed and awk

```
$ cat /proc/meminfo | grep -i memtotal | cut -d: -f 2 | sed 's/^ *//g' | cut -d " " -f 1 | awk '{print $0/1024" MB"}'
3794.33 MB
```


# SED


Given the file palavras


```
degutos@raspberrypi:~ $ cat palavras
casa1	casa1	casa1	casa1
casa2	casa2	casa2	casa1
casa3	casa1	casa3	casa3
casa4	casa4	casa4	casa4
casa5	casa5	casa1	casa5
```


- Use SED to replace a word

```
degutos@raspberrypi:~ $ sed "s/casa1/casa001/g" palavras
casa001	casa001	casa001	casa001
casa2	casa2	casa2	casa001
casa3	casa001	casa3	casa3
casa4	casa4	casa4	casa4
casa5	casa5	casa001	casa5
```

- use -i parameter to save the output to original file

```
$ sed -i "s/casa1/casa001/g" palavras
```

- replace the 3rd occurrence only

```
degutos@raspberrypi:~ $ sed "s/casa1/casa001/3" palavras
casa1	casa1	casa001	casa1
casa2	casa2	casa2	casa1
casa3	casa1	casa3	casa3
casa4	casa4	casa4	casa4
casa5	casa5	casa1	casa5
```

- replace from the 3rd occurrence until the end 

```
degutos@raspberrypi:~ $ sed "s/casa1/casa001/3g" palavras
casa1	casa1	casa001	casa001
casa2	casa2	casa2	casa1
casa3	casa1	casa3	casa3
casa4	casa4	casa4	casa4
casa5	casa5	casa1	casa5
```


- replace from 1st line and 3rd line 

```
degutos@raspberrypi:~ $ sed "1,3 s/casa1/casa001/g" palavras
casa001	casa001	casa001	casa001
casa2	casa2	casa2	casa001
casa3	casa001	casa3	casa3
casa4	casa4	casa4	casa4
casa5	casa5	casa1	casa5
```


- replace on 1st line and 3rd line

```
degutos@raspberrypi:~ $ sed -e "1 s/casa1/casa001/g" -e "3 s/casa1/casa001/g" palavras
casa001	casa001	casa001	casa001
casa2	casa2	casa2	casa1
casa3	casa001	casa3	casa3
casa4	casa4	casa4	casa4
casa5	casa5	casa1	casa5
```



- replace 2nd line the first caracter found and from the 3rd line replace all

degutos@raspberrypi:~ $ sed -e "2 s/casa1/casa001/1g" -e "s/casa1/casa001/g" palavras
casa001	casa001	casa001	casa001
casa2	casa2	casa2	casa001
casa3	casa001	casa3	casa3
casa4	casa4	casa4	casa4
casa5	casa5	casa001	casa5


- replace if a line has no casa2

```
degutos@raspberrypi:~ $ sed "/casa2/! s/casa1/casa001/g" palavras
casa001	casa001	casa001	casa001
casa2	casa2	casa2	casa1
casa3	casa001	casa3	casa3
casa4	casa4	casa4	casa4
casa5	casa5	casa001	casa5
```


- delete line if line starts with casa3

```
degutos@raspberrypi:~ $ sed "/^casa3/d" palavras
casa1	casa1	casa1	casa1
casa2	casa2	casa2	casa1
casa4	casa4	casa4	casa4
casa5	casa5	casa1	casa5
```

