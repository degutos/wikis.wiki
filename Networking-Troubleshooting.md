


# Linux Networking

### Basic commands to check IP configuration

#### ifconfig

This is a deprecated ifconfig command

```
[cloud_user@andregonzaga2c ~]$ ifconfig
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 9001
        inet 172.31.23.199  netmask 255.255.240.0  broadcast 172.31.31.255
        inet6 2a05:d018:85:e102:478f:4148:bfb8:fe06  prefixlen 128  scopeid 0x0<global>
        inet6 fe80::843:8eff:feaa:da0c  prefixlen 64  scopeid 0x20<link>
        ether 0a:43:8e:aa:da:0c  txqueuelen 1000  (Ethernet)
        RX packets 1311  bytes 271498 (265.1 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 1341  bytes 244152 (238.4 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 8  bytes 556 (556.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 8  bytes 556 (556.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

```

#### Showing IP configuration with ip command

```
[cloud_user@andregonzaga2c ~]$ ip a show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 0a:43:8e:aa:da:0c brd ff:ff:ff:ff:ff:ff
    inet 172.31.23.199/20 brd 172.31.31.255 scope global noprefixroute dynamic eth0
       valid_lft 3133sec preferred_lft 3133sec
    inet6 2a05:d018:85:e102:478f:4148:bfb8:fe06/128 scope global noprefixroute dynamic
       valid_lft 437sec preferred_lft 137sec
    inet6 fe80::843:8eff:feaa:da0c/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

#### Nmcli

This is used as Centos and RH Linux version

```
[cloud_user@andregonzaga2c ~]$ nmcli
eth0: connected to System eth0
        "eth0"
        ethernet (vif), 0A:43:8E:AA:DA:0C, hw, mtu 9001
        ip4 default, ip6 default
        inet4 172.31.23.199/20
        route4 0.0.0.0/0
        route4 172.31.16.0/20
        inet6 2a05:d018:85:e102:478f:4148:bfb8:fe06/128
        inet6 fe80::843:8eff:feaa:da0c/64
        route6 fe80::/64
        route6 2a05:d018:85:e102::/64
        route6 ::/0
        route6 ff00::/8
        route6 2a05:d018:85:e102:478f:4148:bfb8:fe06/128

lo: unmanaged
        "lo"
        loopback (unknown), 00:00:00:00:00:00, sw, mtu 65536

DNS configuration:
        servers: 172.31.0.2
        domains: mylabserver.com
        interface: eth0

Use "nmcli device show" to get complete information about known devices and
"nmcli connection show" to get an overview on active connection profiles.
```

#### Showing nmcli with more details

```
[cloud_user@andregonzaga2c ~]$ nmcli device show
GENERAL.DEVICE:                         eth0
GENERAL.TYPE:                           ethernet
GENERAL.HWADDR:                         0A:43:8E:AA:DA:0C
GENERAL.MTU:                            9001
GENERAL.STATE:                          100 (connected)
GENERAL.CONNECTION:                     System eth0
GENERAL.CON-PATH:                       /org/freedesktop/NetworkManager/ActiveConnection/1
WIRED-PROPERTIES.CARRIER:               on
IP4.ADDRESS[1]:                         172.31.23.199/20
IP4.GATEWAY:                            172.31.16.1
IP4.ROUTE[1]:                           dst = 0.0.0.0/0, nh = 172.31.16.1, mt = 100
IP4.ROUTE[2]:                           dst = 172.31.16.0/20, nh = 0.0.0.0, mt = 100
IP4.DNS[1]:                             172.31.0.2
IP4.DOMAIN[1]:                          mylabserver.com
IP6.ADDRESS[1]:                         2a05:d018:85:e102:478f:4148:bfb8:fe06/128
IP6.ADDRESS[2]:                         fe80::843:8eff:feaa:da0c/64
IP6.GATEWAY:                            fe80::87e:efff:fe58:df77
IP6.ROUTE[1]:                           dst = fe80::/64, nh = ::, mt = 100
IP6.ROUTE[2]:                           dst = 2a05:d018:85:e102::/64, nh = ::, mt = 100
IP6.ROUTE[3]:                           dst = ::/0, nh = fe80::87e:efff:fe58:df77, mt = 100
IP6.ROUTE[4]:                           dst = ff00::/8, nh = ::, mt = 256, table=255
IP6.ROUTE[5]:                           dst = 2a05:d018:85:e102:478f:4148:bfb8:fe06/128, nh = ::, mt = 100

GENERAL.DEVICE:                         lo
GENERAL.TYPE:                           loopback
GENERAL.HWADDR:                         00:00:00:00:00:00
GENERAL.MTU:                            65536
GENERAL.STATE:                          10 (unmanaged)
GENERAL.CONNECTION:                     --
GENERAL.CON-PATH:                       --
IP4.ADDRESS[1]:                         127.0.0.1/8
IP4.GATEWAY:                            --
IP6.ADDRESS[1]:                         ::1/128
IP6.GATEWAY:                            --
```

#### Showing route details

```
[cloud_user@andregonzaga2c ~]$ ip route show
default via 172.31.16.1 dev eth0 proto dhcp metric 100
172.31.16.0/20 dev eth0 proto kernel scope link src 172.31.23.199 metric 100
```

```
[cloud_user@andregonzaga2c ~]$ routel
         target            gateway          source    proto    scope    dev tbl
        default        172.31.16.1                     dhcp            eth0
   172.31.16.0/ 20                   172.31.23.199   kernel     link   eth0
      127.0.0.0          broadcast       127.0.0.1   kernel     link     lo local
     127.0.0.0/ 8            local       127.0.0.1   kernel     host     lo local
      127.0.0.1              local       127.0.0.1   kernel     host     lo local
127.255.255.255          broadcast       127.0.0.1   kernel     link     lo local
    172.31.16.0          broadcast   172.31.23.199   kernel     link   eth0 local
  172.31.23.199              local   172.31.23.199   kernel     host   eth0 local
  172.31.31.255          broadcast   172.31.23.199   kernel     link   eth0 local
            ::/ 96     unreachable                                       lo
::ffff:0.0.0.0/ 96     unreachable                                       lo
    2002:a00::/ 24     unreachable                                       lo
   2002:7f00::/ 24     unreachable                                       lo
   2002:a9fe::/ 32     unreachable                                       lo
   2002:ac10::/ 28     unreachable                                       lo
   2002:c0a8::/ 32     unreachable                                       lo
   2002:e000::/ 19     unreachable                                       lo
2a05:d018:85:e102:478f:4148:bfb8:fe06                                      kernel            eth0
2a05:d018:85:e102::/ 64                                       ra            eth0
   3ffe:ffff::/ 32     unreachable                                       lo
        fe80::/ 64                                   kernel            eth0
        default    fe80::87e:efff:fe58:df77                       ra            eth0
        default        unreachable                   kernel              lo
            ::1              local                   unspec              lo local
2a05:d018:85:e102:478f:4148:bfb8:fe06              local                   unspec              lo local
fe80::843:8eff:feaa:da0c              local                   unspec              lo local
        ff00::/ 8                                                      eth0 local
        default        unreachable                   kernel              lo
```

#### How to change network interface name to `eth` 

```
vi /etc/default/grub
```

- Add variable:


GRUB_CMDLINE_LINUX="rd.lvm.lv=centos/swap console=ttyS0,115200n8 vconsole.font=latarcyrheb-sun16 rd.lvm.lv=centos/root crashkernel=auto vconsole.keymap=us `net.ifnames=0 biosdevname=0"`

- Rebuild grub:

```
# grub2-mkconfig -o /boot/grub2/grub.cfg 
```


#### Getting dhcp lease information

```
[cloud_user@andregonzaga1c ~]$ cat /var/lib/dhclient/dhclient--eth0.lease
lease {
  interface "eth0";
  fixed-address 172.31.98.190;
  option subnet-mask 255.255.240.0;
  option dhcp-lease-time 3600;
  option routers 172.31.96.1;
  option dhcp-message-type 5;
  option dhcp-server-identifier 172.31.96.1;
  option domain-name-servers 172.31.0.2;
  option interface-mtu 9001;
  option broadcast-address 172.31.111.255;
  option host-name "ip-172-31-98-190";
  option domain-name "mylabserver.com";
  renew 5 2018/04/27 17:08:51;
  rebind 5 2018/04/27 17:37:39;
  expire 5 2018/04/27 17:45:09;
  ```

#### ARP

Check with ip n (neighbour) and check the arp table

```
[root@andregonzaga ~]# ip n
169.57.25.67 dev eth1 lladdr e4:c7:22:61:90:41 STALE
169.57.25.66 dev eth1 lladdr e4:c7:22:63:bf:41 STALE
169.57.25.65 dev eth1 lladdr 00:00:0c:9f:f0:01 REACHABLE
10.130.75.130 dev eth0 lladdr e4:c7:22:60:27:41 STALE
10.130.75.131 dev eth0 lladdr e4:c7:22:61:12:41 STALE
10.130.75.129 dev eth0 lladdr 00:00:0c:9f:f0:01 REACHABLE
fe80::e6c7:22ff:fe63:bf41 dev eth1 lladdr e4:c7:22:63:bf:41 router STALE
fe80::e6c7:22ff:fe61:9041 dev eth1 lladdr e4:c7:22:61:90:41 router STALE
```


#### Checking DHCPOFFER information

  ```
  [cloud_user@andregonzaga1c ~]$ sudo grep DHCPOFFER /var/log/messages
Oct  8 15:33:07 linuxacademy dhclient[731]: DHCPOFFER from 172.31.112.1
Oct  8 22:11:29 seang2c dhclient[722]: DHCPOFFER from 172.31.112.1
Oct  8 22:49:18 linuxacademy dhclient[725]: DHCPOFFER from 172.31.112.1
Oct 15 14:12:13 seang1c dhclient[720]: DHCPOFFER from 172.31.16.1
Oct 16 14:46:06 linuxacademy dhclient[714]: DHCPOFFER from 172.31.32.1
Oct 17 16:09:32 linuxacademy dhclient[717]: DHCPOFFER from 172.31.32.1
Nov  8 17:30:54 seang1c dhclient[740]: DHCPOFFER from 172.31.112.1
Nov 13 20:32:51 andregonzaga1c dhclient[741]: DHCPOFFER from 172.31.112.1
Nov 14 19:15:57 andregonzaga1c dhclient[736]: DHCPOFFER from 172.31.112.1
Nov 18 10:35:23 andregonzaga1c dhclient[734]: DHCPOFFER from 172.31.112.1
Nov 21 09:48:59 linuxacademy dhclient[737]: DHCPOFFER from 172.31.112.1
```

#### How to know if dhclient is running and which port

```
[root@fedora-28 ~]# ss -tupan  | grep dhclient
udp   UNCONN  0        0                  0.0.0.0:68              0.0.0.0:*      users:(("dhclient",pid=18315,fd=6))
udp   UNCONN  0        0                  0.0.0.0:68              0.0.0.0:*      users:(("dhclient",pid=17493,fd=8))
```

#### How to know current IP configuration

```
[root@fedora-28 ~]# nmcli
enp0s5: connected to enp0s5
        "Red Hat Virtio network device"
        ethernet (virtio_net), 00:1C:42:37:41:4F, hw, mtu 1500
        ip4 default, ip6 default
        inet4 10.211.55.3/24
        route4 0.0.0.0/0
        route4 10.211.55.0/24
        inet6 fdb2:2c26:f4e4:0:21c:42ff:fe37:414f/64
        inet6 fe80::21c:42ff:fe37:414f/64
        route6 ff00::/8
        route6 fe80::/64
        route6 ::/0
        route6 fdb2:2c26:f4e4::/64

virbr0: connected to virbr0
        "virbr0"
        bridge, 52:54:00:8F:04:BE, sw, mtu 1500
        inet4 192.168.122.1/24
        route4 192.168.122.0/24

virbr0-nic: connected to virbr0-nic
        "virbr0-nic"
        tun, 52:54:00:8F:04:BE, sw, mtu 1500
        master virbr0

lo: unmanaged
        "lo"
        loopback (unknown), 00:00:00:00:00:00, sw, mtu 65536

DNS configuration:
        servers: 10.211.55.1
        domains: localdomain
        interface: enp0s5
```

#### Changing to Static IP


```[root@fedora-28 ~]# nmcli connection modify enp0s5 ipv4.method manual ipv4.addresses 10.211.55.50/24 ipv4.gateway 10.211.55.1  ipv4.dns 10.211.55.1 ```

#### Restarting IP configuration

```
[root@fedora-28 ~]# nmcli connection down enp0s5
Connection 'enp0s5' successfully deactivated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/6)
[root@fedora-28 ~]# nmcli connection up enp0s5
Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/7)
```

#### Setting up more IPs to the same Network device

```
[root@fedora-28 ~]# nmcli connection modify enp0s5 ipv4.addresses 10.211.55.50/24,10.211.55.51/24,10.211.55.52/24
```


### Working with bonding 


#### Checking current network config

```
[root@andregonzaga2c ~]# nmcli
eth0: connected to System eth0
        "eth0"
        ethernet (vif), 0A:43:8E:AA:DA:0C, hw, mtu 9001
        ip4 default, ip6 default
        inet4 172.31.23.199/20
        route4 0.0.0.0/0
        route4 172.31.16.0/20
        inet6 2a05:d018:85:e102:478f:4148:bfb8:fe06/128
        inet6 fe80::843:8eff:feaa:da0c/64
        route6 fe80::/64
        route6 2a05:d018:85:e102::/64
        route6 ::/0
        route6 2a05:d018:85:e102:478f:4148:bfb8:fe06/128
        route6 ff00::/8

lo: unmanaged
        "lo"
        loopback (unknown), 00:00:00:00:00:00, sw, mtu 65536

DNS configuration:
        servers: 172.31.0.2
        domains: mylabserver.com
        interface: eth0

Use "nmcli device show" to get complete information about known devices and
"nmcli connection show" to get an overview on active connecti
```

#### Creating new bond interface

```
[root@andregonzaga2c ~]# nmcli connection add con-name bond0 type bond ifname bond0 mode active-backup ip4 192.168.10.5/24
Connection 'bond0' (a6df4c2e-8ee5-4d59-a1bf-21aa2290ee13) successfully added.
[root@andregonzaga2c ~]# nmcli
eth0: connected to System eth0
        "eth0"
        ethernet (vif), 0A:43:8E:AA:DA:0C, hw, mtu 9001
        ip4 default, ip6 default
        inet4 172.31.23.199/20
        route4 0.0.0.0/0
        route4 172.31.16.0/20
        inet6 2a05:d018:85:e102:478f:4148:bfb8:fe06/128
        inet6 fe80::843:8eff:feaa:da0c/64
        route6 fe80::/64
        route6 ff00::/8
        route6 2a05:d018:85:e102::/64
        route6 ::/0
        route6 2a05:d018:85:e102:478f:4148:bfb8:fe06/128

bond0: connected to bond0
        "bond0"
        bond, 2A:24:E1:04:E2:DC, sw, mtu 1500
        inet4 192.168.10.5/24
        route4 192.168.10.0/24

lo: unmanaged
        "lo"
        loopback (unknown), 00:00:00:00:00:00, sw, mtu 65536

DNS configuration:
        servers: 172.31.0.2
        domains: mylabserver.com
        interface: eth0
```

#### Checking only connections

```
[root@andregonzaga2c ~]# nmcli c
NAME         UUID                                  TYPE      DEVICE
bond0        a6df4c2e-8ee5-4d59-a1bf-21aa2290ee13  bond      bond0
System eth0  5fb06bd0-0bb0-7ffb-45f1-d6edd65f3e03  ethernet  eth0
System ens5  8126c120-a964-e959-ff98-ac4973344505  ethernet  --
```


#### install teamd

``` yum install teamd bash-completion -y```

#### Checking Devices

```
[root@ip-10-0-1-11 ~]# nmcli d
DEVICE  TYPE      STATE      CONNECTION
eth0    ethernet  connected  System eth0
eth1    ethernet  connected  Wired connection 1
eth2    ethernet  connected  Wired connection 2
lo      loopback  unmanaged  --
```


#### Deleting current connections

```
[root@ip-10-0-1-11 ~]# nmcli connection delete Wired\ connection\ 1
Connection 'Wired connection 1' (4182685c-fee9-3cc0-ab03-7ec027f4b27b) successfully deleted.
[root@ip-10-0-1-11 ~]# nmcli connection delete Wired\ connection\ 2
Connection 'Wired connection 2' (26ed27a0-9384-398f-b548-9a250fe852e5) successfully deleted.
[root@ip-10-0-1-11 ~]# nmcli c
NAME         UUID                                  TYPE            DEVICE
System eth0  5fb06bd0-0bb0-7ffb-45f1-d6edd65f3e03  802-3-ethernet  eth0
```


[root@ip-10-0-1-11 ~]# nmcli connection add type team con-name Team0 ifname team0
Connection 'Team0' (133b8d93-dcf8-49cc-b190-1ea2755753e6) successfully added.



[root@ip-10-0-1-11 ~]# nmcli connection modify Team0 ipv4.addresses 10.0.1.15/24 ipv4.gateway 10.0
.1.1  ipv4.method manual
[root@ip-10-0-1-11 ~]# nmcli c
NAME         UUID                                  TYPE            DEVICE
System eth0  5fb06bd0-0bb0-7ffb-45f1-d6edd65f3e03  802-3-ethernet  eth0
Team0        133b8d93-dcf8-49cc-b190-1ea2755753e6  team            team0


#### modify Team0 IP and gateway

```
[root@ip-10-0-1-11 ~]# nmcli connection modify Team0 ipv4.addresses 10.0.1.15/24 ipv4.gateway 10.0.1.1 ipv4.method manual
```

#### Add slave1 linked to eth1 and team0

```
[root@ip-10-0-1-11 ~]# nmcli connection add type team-slave con-name slave1 ifname eth1 master team0
Connection 'slave1' (d2333664-886f-495f-9024-97c8944ed5bc) successfully added.
```

#### Add slave2 linked to eth2 and team0

```
[root@ip-10-0-1-11 ~]# nmcli connection add type team-slave con-name slave2 ifname eth2 master team0
Connection 'slave2' (a7076ca9-e9b9-4df6-8abd-4ccf8103323f) successfully added.

```

```
[root@ip-10-0-1-11 ~]# nmcli c
NAME         UUID                                  TYPE            DEVICE
System eth0  5fb06bd0-0bb0-7ffb-45f1-d6edd65f3e03  802-3-ethernet  eth0
Team0        7d2d8ae3-6071-464e-ae7c-3b3d0683be1c  team            team0
slave1       d2333664-886f-495f-9024-97c8944ed5bc  802-3-ethernet  eth1
slave2       a7076ca9-e9b9-4df6-8abd-4ccf8103323f  802-3-ethernet  eth2
```


#### Setting up Team

```
[root@ip-10-0-1-11 ~]# nmcli con up Team0
Connection successfully activated (master waiting for slaves) (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/15)
[root@ip-10-0-1-11 ~]# nmcli con up slave1
Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/18)
[root@ip-10-0-1-11 ~]# nmcli con up slave2
Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/19)
[root@ip-10-0-1-11 ~]#
[root@ip-10-0-1-11 ~]#
[root@ip-10-0-1-11 ~]# nmcli c show
NAME         UUID                                  TYPE            DEVICE
System eth0  5fb06bd0-0bb0-7ffb-45f1-d6edd65f3e03  802-3-ethernet  eth0
Team0        7d2d8ae3-6071-464e-ae7c-3b3d0683be1c  team            team0
slave1       d2333664-886f-495f-9024-97c8944ed5bc  802-3-ethernet  eth1
slave2       a7076ca9-e9b9-4df6-8abd-4ccf8103323f  802-3-ethernet  eth2
```

### Pinging Team0

```
[root@ip-10-0-1-11 ~]# ping -c2 10.0.1.15
PING 10.0.1.15 (10.0.1.15) 56(84) bytes of data.
64 bytes from 10.0.1.15: icmp_seq=1 ttl=64 time=0.037 ms
64 bytes from 10.0.1.15: icmp_seq=2 ttl=64 time=0.048 ms

--- 10.0.1.15 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 999ms
rtt min/avg/max/mdev = 0.037/0.042/0.048/0.008 ms
```


# Name servers

```
[cloud_user@andregonzaga1c ~]$ yum install -y bind bind-utils NetworkManager bash-completion
```

`[cloud_user@andregonzaga1c ~]$ source /etc/profile`


### Main configuration file

```
[root@andregonzaga1c ~]# vim /etc/named.conf
```

### Example file

```
[root@andregonzaga1c ~]# cat /usr/share/doc/bind-9.9.4/sample/etc/named.conf
```

### Adding Local Ip

```
listen-on port 53 { 127.0.0.1;172.31.105.251; };
```

```
allow-query     { localhost; 172.31.105.251/20; };
```

```
allow-transfer { localhost; 172.31.101.217; };
```

```
recursion no;
```

### Adding zones

```
zone "example.com" IN {
 59         type master;
 60         file "forward.example.com" ;
 61         allow-update { none; };
 62 };
 63
 64 zone "31.172.in-addr.arpa" IN {
 65         type master;
 66         file "reverse.example.com";
 67         allow-update  { none; };
 68 };
 69
 ```

## Creating zone file

`[root@andregonzaga1c named]# vi /var/named/forward.example.com`

```
$TTL 86400
@       IN      SOA     ns1.example.com. server1.example.com. (
                2018091291      ;Serial
                3600            ;Refresh
                1800            ;Retry
                604800          ;Expire
                86400           ;Minimum TTL
)

@       IN      NS      ns1.example.com.
@       IN      NS      ns2.example.com.
server1 IN      A       172.31.105.251
ns1     IN      A       172.31.105.251
server2 IN      A       172.31.101.217
ns2     IN      A       172.31.101.217
client1 IN      A       172.31.96.192
```

`[root@andregonzaga1c named]# vi /var/named/reverse.example.com`

```
$TTL 86400
@       IN      SOA     ns1.example.com. server1.example.com. (
                2018091291      ;Serial
                3600            ;Refresh
                1800            ;Retry
                604800          ;Expire
                86400           ;Minimum TTL
)

@       IN      NS      ns1.example.com.
@       IN      NS      ns2.example.com.
server1 IN      A       172.31.105.251
ns1     IN      A       172.31.105.251
server2 IN      A       172.31.101.217
ns2     IN      A       172.31.101.217
client1 IN      A       172.31.101.217
105.251         IN      PTR     server1.example.com.
105.251         IN      PTR     ns1.example.com.
101.217         IN      PTR     server2.example.com.
101.217         IN      PTR     ns2.example.com.
96.192          IN      PTR     client1.example.com.
```

## Checking file's errors

`[root@ip-172-31-101-217 ~]# named-checkconf /etc/named.conf`

 and

`[root@andregonzaga1c named]# named-checkzone example.com /var/named/forward.example.com`

and

`[root@andregonzaga1c named]# named-checkzone example.com /var/named/reverse.example.com`

### Restarting Service

```
[root@andregonzaga1c named]# systemctl enable named && systemctl start named
```

### Dig

```
[root@andregonzaga1c named]# dig example.com
```

```
[root@andregonzaga1c named]# dig @localhost example.com
```

## Setup the slave DNS

```
[root@ip-172-31-101-217 ~]# yum install -y bind bind-utils NetworkManager bash-completion
```

### Setting up the named.conf on slave

        `listen-on port 53 { 127.0.0.1; 172.31.101.217; };`

        `allow-query     { localhost; 172.31.101.217/20; };`
        `recursion no;`


```
[root@ip-172-31-101-217 ~]# vim /etc/named.conf
```

```
zone "example.com" IN {
        type slave;
        file "slaves/example.com.fwd" ;
        masters { 172.31.105.251; };
};

zone "31.172.in-addr.arpa" IN {
type slave;
masters { 172.31.105.251; };
};
```
### Restarting Service

```
[root@ip-172-31-101-217 ~]# systemctl restart named
```

### dig using slave DNS


```
[root@ip-172-31-101-217 ~]# dig @localhost server1.example.com
```



## DNS Troubleshooting

### check communication with curl

`[cloud_user@andregonzaga1c ~]$ curl -I linuxacademy.com`

### Check your order of search

`[cloud_user@andregonzaga1c ~]$ cat /etc/nsswitch.conf | grep hosts`

### check your local configuration

`[root@andregonzaga1c ~]# vi /etc/resolv.conf `


### Check your DNS response

`[cloud_user@andregonzaga1c ~]$ dig linuxacademy.com`

### Check any external DNS like google or something else

`[root@andregonzaga1c ~]# dig @1.1.1.1 linuxacademy.com`

or

`[root@andregonzaga1c ~]# dig @8.8.8.8 linuxacademy.com`


### check if your DNS is responding to port 53

`[root@andregonzaga1c ~]# telnet 172.31.0.2 53`

### Check your route

`[root@andregonzaga1c ~]# route -n`

or

`[root@andregonzaga1c ~]# netstat -r`

### Ping your DNS server

`[root@andregonzaga1c ~]# ping 172.31.0.2`


### Check your NS server - Authority Servers

`[root@andregonzaga1c ~]# dig NS linuxacademy.com`

### Check your response from your Authority Server

`[root@andregonzaga1c ~]# dig @ns-1994.awsdns-57.co.uk linuxacademy.com`

### Check your Cache - TTL

`[root@andregonzaga1c ~]# dig linuxacademy.com +noall +answer`




# Network Connection Troubleshooting


## Nice Tools

- arping
- ping, traceroute, tracepath
- ss, telnet, tcpdump, nc
- dig, service tools


## ss - Check opened ports in the host


```
$ ss -lntp 
```

## curl - Check port 80

```
$ curl -I 172.31.105.251
curl: (7) Failed connect to 172.31.105.251:80; Connection refused
```


### Check route

```
# ip route show
```


### Use telnet against any port

```
[root@andregonzaga2c ~]# telnet  172.31.105.251  80
Trying 172.31.105.251...
telnet: connect to address 172.31.105.251: Connection refused
[root@andregonzaga2c ~]# telnet  172.31.105.251  443
Trying 172.31.105.251...
telnet: connect to address 172.31.105.251: No route to host
```

### nc

- Package Name: nmap-ncat

- Open the server port. Don't forget to open the port on firewall or disable it 
`# nc -l 100` 

`# firewall-cmd --add-port=100/tcp`

- In the client try to reach that port and type anything
`# telnet 172.31.105.251 100`
hello

### tcpdump


#### Listen tcpdump in the server
`# tcpdump port 100`

#### Reach to the server from the client
`# telnet 172.31.105.251 100`

- we won't get any access but server will log the attempt to access

#### tcpdump forcing ethX and client IP
`# tcpdump -i eth0 -n src host 172.31.101.217`

= This will focus only in specific ethX and client host

#### tcpdump writing to a file
`# tcpdump -Ai eth0 host 172.31.101.217 -w /tmp/capture.pcap` 

#### tcpdump reading a file

`# tcpdump -r /tmp/capture.pcap ` 


## How to check in the server [ Firewall ] if a service is running 

```
# systemctl status {firewalld,iptables}
```



## Firewalld icmp block

### To see all icmp types

`[root@andregonzaga1c ~]# firewall-cmd --get-icmptypes `


### How to block icmp

```
[root@andregonzaga1c ~]# firewall-cmd --add-icmp-block=echo-reply
[root@andregonzaga1c ~]# firewall-cmd --add-icmp-block=echo-request
```


OR

```
[root@andregonzaga1c ~]# firewall-cmd --set-target=DROP --permanent
```

and 

```
[root@andregonzaga1c ~]# firewall-cmd --add-icmp-block-inversion
```



### Use arping to pass rules 

```
[root@andregonzaga2c ~]# ping -c3  172.31.105.251
PING 172.31.105.251 (172.31.105.251) 56(84) bytes of data.

--- 172.31.105.251 ping statistics ---
3 packets transmitted, 0 received, 100% packet loss, time 2000ms

[root@andregonzaga2c ~]# arping -c3  172.31.105.251
ARPING 172.31.105.251 from 172.31.101.217 eth0
Unicast reply from 172.31.105.251 [06:34:F2:C8:AA:00]  0.640ms
Unicast reply from 172.31.105.251 [06:34:F2:C8:AA:00]  0.659ms
Unicast reply from 172.31.105.251 [06:34:F2:C8:AA:00]  0.639ms
Sent 3 probes (1 broadcast(s))
Received 3 response(s)
```





# Network communication Troubleshooting

## How to Redirect port 80 to 8080

### Install iptables services

`yum install -y iptables-services`


### Enable service to run

`systemctl enable --now iptables`


### List current iptables rules

`iptables -L`

### Redirecting 80 to 8080
```
# iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
```

```
# iptables -L -t nat
```

### Checking current rules with line number
```
# iptables -L --line-number
```

### Accepting input on 8080

```
# iptables -I INPUT 4 -p tcp -m state --state NEW -m tcp --dport 8080 -j ACCEPT
```

```
# yum install -y httpd
```

### change http port to 8080

```
# vi  /etc/httpd/conf/httpd.conf
```

- Change to port listen 8080

```
# systemctl enable --now httpd
```

### Check port listen
```
# ss -lntp | grep :8080
```

`curl localhost:8080`

`curl $IP_SERVER`


## Redirect port 8080 to internal server - Forward to server dnat

- We are also opening port 80 from local server1

### Redirecting 8080 to internal server

```
# iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 172.31.101.217:80
```
### Masquerade IP that pass through the router

```
# iptables -t nat -A POSTROUTING -j MASQUERADE
```

### Accept forward to internal server dport 80

```
# iptables -I FORWARD -p tcp -d 172.31.101.217 --dport 80 -m state --state NEW -j ACCEPT
```

### Accept forward related and established

```
# iptables -I FORWARD -m state --state RELATED,ESTABLISHED -j ACCEPT
```

### Accept INPUT on port 80 for New

```
# iptables -I INPUT 4 -p tcp -m state --state NEW --dport 80 -j ACCEPT
```

### Allow routing ip_forward

```
# echo 1 > /proc/sys/net/ipv4/ip_forward
```

## Using firewalld to FORWARD

### Reseting iptables rules and enabling firewalld

```
[root@andregonzaga1c html]# systemctl stop iptables
[root@andregonzaga1c html]# systemctl mask iptables
Created symlink from /etc/systemd/system/iptables.service to /dev/null.
[root@andregonzaga1c html]# systemctl unmask firewalld
Removed symlink /etc/systemd/system/firewalld.service.
[root@andregonzaga1c html]# systemctl enable --now firewalld
Created symlink from /etc/systemd/system/dbus-org.fedoraproject.FirewallD1.service to /usr/lib/systemd/system/firewalld.service.
Created symlink from /etc/systemd/system/multi-user.target.wants/firewalld.service to /usr/lib/systemd/system/firewalld.service.
```

### Redirecting port 80 to 8080

# vi /etc/httpd/conf/httpd.conf

- change Listen to 8080

# systemctl restart httpd


Redirect port 80 to 8080
```
# firewall-cmd --add-forward-port=port=80:proto=tcp:toport=8080
```

### Checking current rules

```
[root@andregonzaga1c html]# firewall-cmd --list-all
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: eth0
  sources:
  services: dhcpv6-client ssh andre ntp ftp vnc-server http dns myservice myservice2
  ports: 1234/tcp
  protocols:
  masquerade: no
  forward-ports: port=80:proto=tcp:toport=8080:toaddr=
  source-ports:
  icmp-blocks:
  rich rules:
  ```

### Removing rules

```
# firewall-cmd --remove-forward-port=port=80:proto=tcp:toport=8080
```


### Redirecting 8080 to internal server port 80

```
[root@andregonzaga1c html]# firewall-cmd --add-forward-port=port=8080:proto=tcp:toport=80:toaddr=172.31.101.217
success
[root@andregonzaga1c html]# firewall-cmd --add-masquerade
success
```


# SSH Tunel

- Consider this topology 

`Client1 ---> Firewall/Router ---> Server2`


## Creating a port Local to access server behind router/firewall

- This can be used when you want access router service and server2 service from your laptop outside of the network
- Run this from your laptop to router/firewall

```
# ssh -L 8080:$IP_Behind_Firewall:80 cloud_user@$IP_Firewall
```
- 8080: is the localport, the laptop port
- 80 is the server2 port which has the service. Not the firewall

* Other example

## Accessing 8080 to server2 content and 80 to firewall/router content

```
# ssh -L 8080:$IP_Behind_Firewall:80 -L 80:$IP_Firewall:80 cloud_user@$IP_Firewall
```

## Creating a port on the router/firewall redirecting to localhost laptop

- This can be used when a boss wants to access a laptop content outside of the network
- Run this from laptop to firewall/router

```
# ssh -R 8080:localhost:80 cloud_user@$IP_Firewall
```


- 8080 is port on the router/firewall which will be accessed 
- 80 is localhost port where the service is available 
- For this to work needs to change one variable in /etc/ssh/sshd_config `GatewayPorts yes` remove comment and restart httpd

- to test on the internal server/boss computer: $ curl $IP_firewall:8080 This should display laptop content  


## Creating ssh socks proxy 


```
$ ssh -D 8080 cloud_user@$IP_Firewall
```
- Set your Browser Proxy Configuration to access your localhost on port 80. Then try to access all internal through the browser


# Squid proxy

### Install squid

```
# yum install -y squid
```


### Enable squid

```
# systemctl enable --now squid
```


### Showing only valid lines in the config file

```
# cat /etc/squid/squid.conf |  grep  "^[^#]"
```

### Set http_proxy variable

```
[root@ip-172-31-96-192 ~]# export http_proxy="http://172.31.105.251:3128"
```

### Testing proxy from our client

```
[root@ip-172-31-96-192 ~]# curl -I linuxacademy.com

```

### Checking logs on the squid server 

```
[root@andregonzaga1c ~]# tail /var/log/squid/access.log 
1544473208.064    165 172.31.96.192 TCP_MISS/302 397 HEAD http://linuxacademy.com/ - HIER_DIRECT/52.6.71.10 text/html

```


### Creating blacklist rule

```
# vi /etc/squid/squid.conf

```
- Add this acl to the file

```
#
# INSERT YOUR OWN RULE(S) HERE TO ALLOW ACCESS FROM YOUR CLIENTS
#

acl blacklist dstdomain .linuxacademy.com
http_access deny blacklist
```

### Restart squid

```
# systemctl restart squid

```

### Trying to access blacklist address from the client and getting denied 

```
[root@ip-172-31-96-192 ~]# curl -I linuxacademy.com
HTTP/1.1 403 Forbidden
Server: squid/3.5.20
Mime-Version: 1.0
Date: Mon, 10 Dec 2018 20:25:34 GMT
Content-Type: text/html;charset=utf-8
Content-Length: 3571
X-Squid-Error: ERR_ACCESS_DENIED 0
Vary: Accept-Language
Content-Language: en
X-Cache: MISS from andregonzaga1c.mylabserver.com
X-Cache-Lookup: NONE from andregonzaga1c.mylabserver.com:3128
Via: 1.1 andregonzaga1c.mylabserver.com (squid/3.5.20)
Connection: keep-alive
```





# How to Install SpeedTest-CLI 

```
curl -Lo speedtest-cli https://raw.githubusercontent.com/sivel/speedtest-cli/master/speedtest.py
chmod +x speedtest-cli
```

## Running SpeedTest-CLI 

```
[cloud_user@andregonzaga1c ~]$ ./speedtest-cli 
Retrieving speedtest.net configuration...
Testing from Amazon.com (34.245.171.75)...
Retrieving speedtest.net server list...
Selecting best server based on ping...
Hosted by Vodafone IE (Dublin) [1.78 km]: 3.199 ms
Testing download speed................................................................................
Download: 299.66 Mbit/s
Testing upload speed................................................................................................
Upload: 669.59 Mbit/s
```


# Load Balancing with HAProxy


```
 Client1 ==> HAProxy ==> Server1 
		      \\==> Server2
```

- Server1 and Server2 will run httpd on port 8080
- HAProxy will balance connections to server1 and server2


## Installing HAProxy on HA Server

```
# yum install -y haproxy
```

- Make sure port 80 is open on haproxy and 8080 on server1 and server2

```
[root@andregonzaga1c ~]# vi /etc/haproxy/haproxy.cfg 

```

- Delete all lines under    ` maxconn                 3000`

- Add the content below

```
frontend demo_app
   bind *:80
   mode http
   default_backend apache_nodes

backend apache_nodes
   mode http
   balance roundrobin
   option forwardfor
   server node1 $IP_Server1:8080 check
   server node2 $IP_Server2:8080 check
```

- Restart haproxy server and test

```
[root@andregonzaga1c ~]# curl $IP_HAProxy
<h1> Server1 </h1>
[root@andregonzaga1c ~]# curl $IP_HAProxy
<h1> Server2 </h1>

```

### Creating bash to run 10 times

```
[root@andregonzaga1c ~]# for i in {1..10}; do curl localhost; done
<h1> Client1 </h1>
<h1> Server2 </h1>
<h1> Client1 </h1>
<h1> Server2 </h1>
<h1> Client1 </h1>
<h1> Server2 </h1>
<h1> Client1 </h1>
<h1> Server2 </h1>
<h1> Client1 </h1>
<h1> Server2 </h1>
```

# Installing nginx as Load Balancing


- Server1 and Server2 should run on port 80


```
[root@andregonzaga1c ~]# yum install -y epel-release
[root@andregonzaga1c ~]# yum install -y nginx
```

### Setup configuration file
```
[root@andregonzaga1c ~]# vim /etc/nginx/nginx.conf
```

- delete from `worker_connections 1024; }` to end 

### Add the below config

```
http {
        upstream demoapp {
        server 172.31.101.217;
        server 172.31.96.192;
        }

        server {
                listen 80;
        location / {
                proxy_pass http://demoapp;
                }
        }
}

```

- restart nginx and test

```
[root@andregonzaga1c ~]# for i in {1..10};do curl localhost; done
<h1> Client1 </h1>
<h1> Server2 </h1>
<h1> Client1 </h1>
<h1> Server2 </h1>
<h1> Client1 </h1>
<h1> Server2 </h1>
<h1> Client1 </h1>
<h1> Server2 </h1>
<h1> Client1 </h1>
<h1> Server2 </h1>

```


# How to grep OR - for two or more arguments 

```
[root@agonzaga2 ~]# ls -l | grep 'hardcopy\|original'
-rw-r--r--. 1 root root   611 Feb 15 05:21 hardcopy.1
-rw-------. 1 root root  1372 Jan  4 15:29 original-ks.cfg
```

or

```
[root@agonzaga2 ~]# ls -l | grep -e hardcopy -e original
-rw-r--r--. 1 root root   611 Feb 15 05:21 hardcopy.1
-rw-------. 1 root root  1372 Jan  4 15:29 original-ks.cfg
```



# How to troubleshoot Network issue with MariaDB

## Scenario 

- 02 Servers:
- Mariadb-client -> app server
- Mariadb-server -> IP: 10.0.1.105 ; User: remote ; Mysql Password: astrongpass
  

- Command to connect to MariaDB server from the client:

```
$ mysql -u remote -h 10.0.1.105 -pastrongpass
```

### Trying to connect to MariaDB server

```
[cloud_user@app ~]$ mysql -u remote -h 10.0.1.105 -pastrongpass
ERROR 2002 (HY000): Can't connect to MySQL server on '10.0.1.105' (115)
[cloud_user@app ~]$
```

- As we see we can't connect to MariaDB server with our credentials. So we are able to replicate the issue.
- Lets check network communication with ping 


```
[cloud_user@app ~]$ ping -c3 10.0.1.105
PING 10.0.1.105 (10.0.1.105) 56(84) bytes of data.
64 bytes from 10.0.1.105: icmp_seq=1 ttl=64 time=0.362 ms
64 bytes from 10.0.1.105: icmp_seq=2 ttl=64 time=0.329 ms
64 bytes from 10.0.1.105: icmp_seq=3 ttl=64 time=0.315 ms

--- 10.0.1.105 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2029ms
rtt min/avg/max/mdev = 0.315/0.335/0.362/0.024 ms
```

- As we can see we are able to ping the MariaDB server from the client
- Lets check if MariaDB is running on the server


### Checking if MariaDB service is running on the server

```
[cloud_user@db ~]$ systemctl status mariadb
● mariadb.service - MariaDB 10.3 database server
   Loaded: loaded (/usr/lib/systemd/system/mariadb.service; enabled; vendor preset: >
   Active: active (running) since Fri 2024-02-23 19:12:03 UTC; 10min ago
     Docs: man:mysqld(8)
           https://mariadb.com/kb/en/library/systemd/
 Main PID: 7082 (mysqld)
   Status: "Taking your SQL requests now..."
    Tasks: 30 (limit: 10548)
   Memory: 88.7M
   CGroup: /system.slice/mariadb.service
           └─7082 /usr/libexec/mysqld --basedir=/usr

Feb 23 19:12:03 db mysql-prepare-db-dir[7015]: '/usr/bin/mysql_secure_installation'
Feb 23 19:12:03 db mysql-prepare-db-dir[7015]: which will also give you the option o>
Feb 23 19:12:03 db mysql-prepare-db-dir[7015]: databases and anonymous user created >
Feb 23 19:12:03 db mysql-prepare-db-dir[7015]: strongly recommended for production s>
Feb 23 19:12:03 db mysql-prepare-db-dir[7015]: See the MariaDB Knowledgebase at http>
Feb 23 19:12:03 db mysql-prepare-db-dir[7015]: Please report any problems at http://>
Feb 23 19:12:03 db mysql-prepare-db-dir[7015]: The latest information about MariaDB >
Feb 23 19:12:03 db mysql-prepare-db-dir[7015]: Consider joining MariaDB's strong and>
Feb 23 19:12:03 db mysql-prepare-db-dir[7015]: https://mariadb.org/get-involved/
Feb 23 19:12:03 db systemd[1]: Started MariaDB 10.3 database server.
```

- As we see MariaDB service is running on the Server successfully.
- Lets check if the MariaDB port is open on the server

```
[cloud_user@db ~]$ ss -tupan
Netid  State   Recv-Q  Send-Q     Local Address:Port    Peer Address:Port   Process
udp    UNCONN  0       0          192.168.122.1:53           0.0.0.0:*
udp    UNCONN  0       0         0.0.0.0%virbr0:67           0.0.0.0:*
udp    ESTAB   0       0        10.0.1.105%eth0:68          10.0.1.1:67
udp    UNCONN  0       0                0.0.0.0:111          0.0.0.0:*
udp    UNCONN  0       0                0.0.0.0:5353         0.0.0.0:*
udp    UNCONN  0       0              127.0.0.1:323          0.0.0.0:*
udp    UNCONN  0       0                0.0.0.0:35194        0.0.0.0:*
udp    UNCONN  0       0                   [::]:111             [::]:*
udp    UNCONN  0       0                   [::]:59515           [::]:*
udp    UNCONN  0       0                   [::]:5353            [::]:*
udp    UNCONN  0       0                  [::1]:323             [::]:*
tcp    LISTEN  0       128              0.0.0.0:111          0.0.0.0:*
tcp    LISTEN  0       32         192.168.122.1:53           0.0.0.0:*
tcp    LISTEN  0       128              0.0.0.0:22           0.0.0.0:*
tcp    ESTAB   0       0             10.0.1.105:22      78.19.34.159:61425
tcp    LISTEN  0       80                     *:3306               *:*
tcp    LISTEN  0       128                 [::]:111             [::]:*
tcp    LISTEN  0       128                 [::]:22              [::]:*
```

- As we see we have the `port 3306` open on the server 


### Trying to use NC command to reach the server on port 3306 from the client


```
[cloud_user@app ~]$ nc 10.0.1.105 3306
Ncat: No route to host.
```

- As we see from the client we can not reach the server on port 3306, something is definetly blocking us.
- Lets stop the MariaDB service and open NC in the same port. Lets see is something in MariaDB service is preventing us to access it.


```
[cloud_user@db ~]$ sudo systemctl stop mariadb


[cloud_user@db ~]$ sudo systemctl status mariadb
● mariadb.service - MariaDB 10.3 database server
   Loaded: loaded (/usr/lib/systemd/system/mariadb.service; enabled; vendor preset: >
   Active: inactive (dead) since Fri 2024-02-23 19:31:13 UTC; 14s ago
     Docs: man:mysqld(8)
           https://mariadb.com/kb/en/library/systemd/
  Process: 7082 ExecStart=/usr/libexec/mysqld --basedir=/usr $MYSQLD_OPTS $_WSREP_NE>
 Main PID: 7082 (code=exited, status=0/SUCCESS)
   Status: "MariaDB server is down"

Feb 23 19:12:03 db mysql-prepare-db-dir[7015]: strongly recommended for production s>
Feb 23 19:12:03 db mysql-prepare-db-dir[7015]: See the MariaDB Knowledgebase at http>
Feb 23 19:12:03 db mysql-prepare-db-dir[7015]: Please report any problems at http://>
Feb 23 19:12:03 db mysql-prepare-db-dir[7015]: The latest information about MariaDB >
Feb 23 19:12:03 db mysql-prepare-db-dir[7015]: Consider joining MariaDB's strong and>
Feb 23 19:12:03 db mysql-prepare-db-dir[7015]: https://mariadb.org/get-involved/
Feb 23 19:12:03 db systemd[1]: Started MariaDB 10.3 database server.
Feb 23 19:31:12 db systemd[1]: Stopping MariaDB 10.3 database server...
Feb 23 19:31:13 db systemd[1]: mariadb.service: Succeeded.
Feb 23 19:31:13 db systemd[1]: Stopped MariaDB 10.3 database server.
```

#### Use NC as a server and listen on port 3306

```
[cloud_user@db ~]$ nc -l 3306

```
- Lets leave this command running on the server while we use NC from the client to try to reach this same port 3306 since NC is listening on port 3306.


#### Use NC as a client to reach the server on port 3306

```
[cloud_user@app ~]$ nc 10.0.1.105 3306
Ncat: No route to host.
```

- As we see NC is listening on server on port 3306 but from the client we can not reach the server


#### Starting again the MariaDB service on Server 

```
[cloud_user@db ~]$ sudo systemctl enable --now mariadb
[cloud_user@db ~]$

[cloud_user@db ~]$ systemctl status mariadb
● mariadb.service - MariaDB 10.3 database server
   Loaded: loaded (/usr/lib/systemd/system/mariadb.service; enabled; vendor preset: >
   Active: active (running) since Fri 2024-02-23 19:36:08 UTC; 28s ago
     Docs: man:mysqld(8)
           https://mariadb.com/kb/en/library/systemd/
 Main PID: 7903 (mysqld)
   Status: "Taking your SQL requests now..."
    Tasks: 30 (limit: 10548)
   Memory: 71.9M
   CGroup: /system.slice/mariadb.service
           └─7903 /usr/libexec/mysqld --basedir=/usr

Feb 23 19:36:08 db systemd[1]: Starting MariaDB 10.3 database server...
Feb 23 19:36:08 db mysql-prepare-db-dir[7864]: Database MariaDB is probably initiali>
Feb 23 19:36:08 db mysql-prepare-db-dir[7864]: If this is not the case, make sure th>
Feb 23 19:36:08 db systemd[1]: Started MariaDB 10.3 database server.
```


### Checking firewall on the server

```
[cloud_user@db ~]$ sudo firewall-cmd --list-all
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: eth0
  sources:
  services: cockpit dhcpv6-client ssh
  ports:
  protocols:
  forward: no
  masquerade: no
  forward-ports:
  source-ports:
  icmp-blocks:
  rich rules:
```

- As we see we don't have MariaDB in `services` this might be preventing access. Lets open the firewall

#### Opening the firewall

```
[cloud_user@db ~]$ sudo firewall-cmd --permanent --zone=public --add-service=mysql
success


[cloud_user@db ~]$ sudo firewall-cmd --reload
success


[cloud_user@db ~]$ sudo firewall-cmd --list-all
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: eth0
  sources:
  services: cockpit dhcpv6-client mysql ssh
  ports:
  protocols:
  forward: no
  masquerade: no
  forward-ports:
  source-ports:
  icmp-blocks:
  rich rules:
```

- As we see now we have mysql added to services. Lets test again


### Connecting to Mysql after firewall change

```
[cloud_user@app ~]$ mysql -u remote -h 10.0.1.105 -pastrongpass
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 8
Server version: 10.3.39-MariaDB MariaDB Server

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]>
```

#### Creating a new database and testing

```
MariaDB [(none)]> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
+--------------------+
3 rows in set (0.002 sec)
```

```
MariaDB [(none)]> create database test;
Query OK, 1 row affected (0.001 sec)


MariaDB [(none)]> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| test               |
+--------------------+
4 rows in set (0.001 sec)
```


- From the server lets see the new database created test:
  

```
[root@db ~]# mysql
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 17
Server version: 10.3.39-MariaDB MariaDB Server

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| test               |
+--------------------+
4 rows in set (0.000 sec)

```


# Managing Basic Networking on RHEL 8


## Checking network devices status

```
cloud_user@server1: ~ $ nmcli device status
DEVICE  TYPE      STATE                   CONNECTION
eth0    ethernet  connected               System eth0
virbr0  bridge    connected (externally)  virbr0
eth1    ethernet  disconnected            --
lo      loopback  unmanaged               --
```

- As we see we have one eth1 ethernet disconnected.
- We can also see that the interface is UP but there is not IP Address:

```
cloud_user@server1: ~ $ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
    link/ether 0e:8f:47:16:f7:f9 brd ff:ff:ff:ff:ff:ff
    inet 10.0.1.96/24 brd 10.0.1.255 scope global dynamic noprefixroute eth0
       valid_lft 3209sec preferred_lft 3209sec
    inet6 fe80::c8f:47ff:fe16:f7f9/64 scope link
       valid_lft forever preferred_lft forever
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 0e:ec:1d:dd:07:63 brd ff:ff:ff:ff:ff:ff
4: virbr0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default qlen 1000
    link/ether 52:54:00:c4:a9:fd brd ff:ff:ff:ff:ff:ff
    inet 192.168.122.1/24 brd 192.168.122.255 scope global virbr0
       valid_lft forever preferred_lft forever
```


- Lets show only information regarding to eth1

```
cloud_user@server1: ~ $ ip a show eth1
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 0e:ec:1d:dd:07:63 brd ff:ff:ff:ff:ff:ff
```

## Checking network configuration file

```
cloud_user@server1: ~ $ cd /etc/sysconfig/network-scripts/
cloud_user@server1: network-scripts $

cloud_user@server1: network-scripts $ ls ifcfg-eth*
ifcfg-eth0
```

- As we see we have only ifcfg-eth0 but not ifcfg-eth1, we will need to create this file manually

```
cloud_user@server1: network-scripts $ sudo cp ifcfg-eth0 ifcfg-eth1
[sudo] password for cloud_user:
cloud_user@server1: network-scripts $
```

```
cloud_user@server1: network-scripts $ ls ifcfg-eth*
ifcfg-eth0  ifcfg-eth1
```

### Lets open two files with vim at once separated in two different window

```
cloud_user@server1: network-scripts $ sudo vim -O ifcfg-eth0 ifcfg-eth1
```

INTERESTING:
- We can use vim -O to open two different files in two window. To alternate window we can use Ctrl + w. Some systems this cmd might close your window or not work, in my case I use iTerm2 and I need to click Ctrl + w twice.

- VIM trick:
  - To delete everything on a file we can gg to go to begining of the file. Type dG, this will delete all content 
- Lets create the content of ifcfg-eth1 file:

```
BOOTPROTO=static
DEVICE=eth1
HWADDR=0e:ec:1d:dd:07:63
ONBOOT=yes
TYPE=Ethernet
STARTMODE=auto
IPADDR=10.0.1.21
NETMASK=255.255.255.0
```

- To get the MacAddress while we are in VIM we can use the below command 

```
:!ip a s eth1
```

- Then we can copy `0e:ec:1d:dd:07:63 ` and enter afterwards we will get back to vim to paste the content 

- Lets now confirm we still don't have the IPs or device is still disconnected

```
loud_user@server1: network-scripts $ nmcli device status
DEVICE  TYPE      STATE                   CONNECTION
eth0    ethernet  connected               System eth0
virbr0  bridge    connected (externally)  virbr0
eth1    ethernet  disconnected            --
lo      loopback  unmanaged               --


cloud_user@server1: network-scripts $ ip a s eth1
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 02:3c:75:6b:5d:a1 brd ff:ff:ff:ff:ff:ff
```


- lets now put the new interface up

```
cloud_user@server1: network-scripts $ sudo ifup eth1
[sudo] password for cloud_user:
WARN      : [ifup] You are using 'ifup' script provided by 'network-scripts', which are now deprecated.
WARN      : [ifup] 'network-scripts' will be removed in one of the next major releases of RHEL.
WARN      : [ifup] It is advised to switch to 'NetworkManager' instead - it provides 'ifup/ifdown' scripts as well.
```

```
cloud_user@server1: network-scripts $ nmcli device status
DEVICE  TYPE      STATE                   CONNECTION
eth0    ethernet  connected               System eth0
eth1    ethernet  connected               System eth1
virbr0  bridge    connected (externally)  virbr0
lo      loopback  unmanaged               --
```

- As we see we have now eth1 connected

```
cloud_user@server1: network-scripts $ ip a show eth1
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 0e:ec:1d:dd:07:63 brd ff:ff:ff:ff:ff:ff
    inet 10.0.1.21/24 brd 10.0.1.255 scope global noprefixroute eth1
       valid_lft forever preferred_lft forever
    inet6 fe80::cec:1dff:fedd:763/64 scope link
       valid_lft forever preferred_lft forever
```

#### Lets check the IP Address of two devices at once


- There is a little trick here in order to run two commands and send pipe both to grep cmd 

```
$ { ip a s eth0 ; ip a s eth1 ; } | grep inet\
    inet 10.0.1.96/24 brd 10.0.1.255 scope global dynamic noprefixroute eth0
    inet 10.0.1.21/24 brd 10.0.1.255 scope global noprefixroute eth1
```

Note: After the `inet\ ` we need to type a space

- With the above command and trick we can run two cmds and only one grep 
  
```
cloud_user@server1: network-scripts $ { ip a s eth0 ; ip a s eth1 ; } | grep inet\
    inet 10.0.1.96/24 brd 10.0.1.255 scope global dynamic noprefixroute eth0
    inet 10.0.1.21/24 brd 10.0.1.255 scope global noprefixroute eth1
```

#### Pinging one interface with another one

- We can use ping -I to specify which interface we want to use:

```
cloud_user@server1: network-scripts $ ping -c 3 -I 10.0.1.96 10.0.1.21
PING 10.0.1.21 (10.0.1.21) from 10.0.1.96 : 56(84) bytes of data.
64 bytes from 10.0.1.21: icmp_seq=1 ttl=64 time=0.055 ms
64 bytes from 10.0.1.21: icmp_seq=2 ttl=64 time=0.048 ms
64 bytes from 10.0.1.21: icmp_seq=3 ttl=64 time=0.048 ms

--- 10.0.1.21 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2051ms
rtt min/avg/max/mdev = 0.048/0.050/0.055/0.006 ms


cloud_user@server1: network-scripts $ ping -c 3 -I 10.0.1.21 10.0.1.96
PING 10.0.1.96 (10.0.1.96) from 10.0.1.21 : 56(84) bytes of data.
64 bytes from 10.0.1.96: icmp_seq=1 ttl=64 time=0.044 ms
64 bytes from 10.0.1.96: icmp_seq=2 ttl=64 time=0.047 ms
64 bytes from 10.0.1.96: icmp_seq=3 ttl=64 time=0.049 ms

--- 10.0.1.96 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2067ms
rtt min/avg/max/mdev = 0.044/0.046/0.049/0.008 ms
```


#### Lets show again the IPv4 and IPv6 in one command

```
cloud_user@server1: network-scripts $ { ip a s eth0 ; ip a s eth1 ; } | grep 'inet\|inet6'
    inet 10.0.1.158/24 brd 10.0.1.255 scope global dynamic noprefixroute eth0
    inet6 fe80::1c:f1ff:fe2c:3137/64 scope link
    inet 10.0.1.21/24 brd 10.0.1.255 scope global noprefixroute eth1
    inet6 fe80::3c:75ff:fe6b:5da1/64 scope link
```

- Nice command above ^^^^ 




## Configure hostname

```
loud_user@server1: ~ $ sudo yum whatprovides dig
Last metadata expiration check: 0:01:17 ago on Fri 23 Feb 2024 21:15:56 UTC.
bind-utils-32:9.11.4-16.P2.el8.x86_64 : Utilities for querying DNS name servers
Repo        : rhel-8-appstream-rhui-rpms
Matched from:
Filename    : /usr/bin/dig

bind-utils-32:9.11.4-17.P2.el8_0.x86_64 : Utilities for querying DNS name servers
Repo        : rhel-8-appstream-rhui-rpms
Matched from:
Filename    : /usr/bin/dig

bind-utils-32:9.11.4-17.P2.el8_0.1.x86_64 : Utilities for querying DNS name servers
Repo        : rhel-8-appstream-rhui-rpms
Matched from:
Filename    : /usr/bin/dig

bind-utils-32:9.11.4-26.P2.el8.x86_64 : Utilities for querying DNS name servers
Repo        : rhel-8-appstream-rhui-rpms
Matched from:
Filename    : /usr/bin/dig
...
```

### Installing bind-utils and debuging some hostname

```
cloud_user@server1: ~ $ sudo yum install -y bind-utils
```

- Lets ping some name

```
cloud_user@server1: ~ $ ping linux.com
PING linux.com (10.20.30.40) 56(84) bytes of data.
^C
--- linux.com ping statistics ---
6 packets transmitted, 0 received, 100% packet loss, time 5105ms
```
- As we see we were not able to ping, icmp might be blocked although we are interested in that IP which seems really odd 10.20.30.40
- lets check our resolv.conf file 


```
cloud_user@server1: ~ $ cat /etc/resolv.conf
# Generated by NetworkManager
search ec2.internal
nameserver 10.0.0.2
```

```
cloud_user@server1: ~ $ dig @10.0.0.2 linux.com

; <<>> DiG 9.11.36-RedHat-9.11.36-11.el8_9 <<>> @10.0.0.2 linux.com
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 19880
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
;; QUESTION SECTION:
;linux.com.			IN	A

;; ANSWER SECTION:
linux.com.		300	IN	A	23.185.0.3

;; Query time: 21 msec
;; SERVER: 10.0.0.2#53(10.0.0.2)
;; WHEN: Fri Feb 23 21:23:15 UTC 2024
;; MSG SIZE  rcvd: 54

```

- As we see above the name for linux.com is 23.185.0.3 and this is not the ip we are ping above, something is not right in /etc/hosts 

```
cloud_user@server1: ~ $ cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

# Cloud Server Hostname mapping
172.31.99.37 seang4c.mylabserver.com
172.31.121.243   michaelbunch11c.mylabserver.com
10.20.30.40 linux.com
```

- As we see the file /etc/hosts is mentioning linux.com is 10.20.30.40 and we need to remove that line
- After removing that line from the file we get the right IP address:

```
cloud_user@server1: ~ $ ping linux.com
PING linux.com (23.185.0.3) 56(84) bytes of data.
^C
--- linux.com ping statistics ---
4 packets transmitted, 0 received, 100% packet loss, time 3071ms
```



### Configure Network service to start automatically at the boot

```
cloud_user@server1: ~ $ nmcli device status
DEVICE  TYPE      STATE                   CONNECTION
eth0    ethernet  connected               System eth0
eth1    ethernet  connected               System eth1
virbr0  bridge    connected (externally)  virbr0
lo      loopback  unmanaged               --
```

```
cloud_user@server1: ~ $ nmcli connection show
NAME         UUID                                  TYPE      DEVICE
System eth0  5fb06bd0-0bb0-7ffb-45f1-d6edd65f3e03  ethernet  eth0
System eth1  9c92fad9-6ecb-3e6c-eb4d-8a47c6f50c04  ethernet  eth1
virbr0       8357f168-c99d-4ea3-8136-6747ddbfa8a5  bridge    virbr0
ens3         296aba3f-8bdd-4750-adaa-3ec9aefc4325  ethernet  --
```


```
cloud_user@server1: ~ $ sudo systemctl status NetworkManager
[sudo] password for cloud_user:
● NetworkManager.service - Network Manager
   Loaded: loaded (/usr/lib/systemd/system/NetworkManager.service; enabled; vendor preset: enabled)
   Active: active (running) since Fri 2024-02-23 20:56:39 UTC; 35min ago
     Docs: man:NetworkManager(8)
  Process: 2347 ExecReload=/usr/bin/busctl call org.freedesktop.NetworkManager /org/freedesktop/NetworkManager org.freedesktop.NetworkManager Reload u 0 (code=exited, stat>
 Main PID: 1008 (NetworkManager)
    Tasks: 3 (limit: 23384)
   Memory: 7.3M
   CGroup: /system.slice/NetworkManager.service
           └─1008 /usr/sbin/NetworkManager --no-daemon

Feb 23 21:09:56 server1 NetworkManager[1008]: <info>  [1708722596.1990] policy: auto-activating connection 'System eth1' (9c92fad9-6ecb-3e6c-eb4d-8a47c6f50c04)
Feb 23 21:09:56 server1 NetworkManager[1008]: <info>  [1708722596.1995] device (eth1): Activation: starting connection 'System eth1' (9c92fad9-6ecb-3e6c-eb4d-8a47c6f50c04)
Feb 23 21:09:56 server1 NetworkManager[1008]: <info>  [1708722596.1995] device (eth1): state change: disconnected -> prepare (reason 'none', sys-iface-state: 'managed')
Feb 23 21:09:56 server1 NetworkManager[1008]: <info>  [1708722596.1997] device (eth1): state change: prepare -> config (reason 'none', sys-iface-state: 'managed')
Feb 23 21:09:56 server1 NetworkManager[1008]: <info>  [1708722596.2004] device (eth1): state change: config -> ip-config (reason 'none', sys-iface-state: 'managed')
Feb 23 21:09:56 server1 NetworkManager[1008]: <info>  [1708722596.2012] device (eth1): state change: ip-config -> ip-check (reason 'none', sys-iface-state: 'managed')
Feb 23 21:09:56 server1 NetworkManager[1008]: <info>  [1708722596.2271] device (eth1): state change: ip-check -> secondaries (reason 'none', sys-iface-state: 'managed')
Feb 23 21:09:56 server1 NetworkManager[1008]: <info>  [1708722596.2274] device (eth1): state change: secondaries -> activated (reason 'none', sys-iface-state: 'managed')
Feb 23 21:09:56 server1 NetworkManager[1008]: <info>  [1708722596.2278] device (eth1): Activation: successful, device activated.
Feb 23 21:26:39 server1 NetworkManager[1008]: <info>  [1708723599.9653] dhcp4 (eth0): state changed new lease, address=10.0.1.158
```


```
cloud_user@server1: ~ $ sudo journalctl -u NetworkManager
-- Logs begin at Fri 2024-02-23 20:54:33 UTC, end at Fri 2024-02-23 21:33:07 UTC. --
Feb 23 20:56:38 ip-10-0-1-158.ec2.internal systemd[1]: Starting Network Manager...
Feb 23 20:56:39 ip-10-0-1-158.ec2.internal NetworkManager[1008]: <info>  [1708721799.3813] NetworkManager (version 1.40.0-5.el8_7) is starting... (boot:796410f5-612c-4059->
Feb 23 20:56:39 ip-10-0-1-158.ec2.internal NetworkManager[1008]: <info>  [1708721799.3817] Read config: /etc/NetworkManager/NetworkManager.conf
Feb 23 20:56:39 ip-10-0-1-158.ec2.internal systemd[1]: Started Network Manager.
Feb 23 20:56:39 ip-10-0-1-158.ec2.internal NetworkManager[1008]: <info>  [1708721799.3903] bus-manager: acquired D-Bus service "org.freedesktop.NetworkManager"
Feb 23 20:56:39 ip-10-0-1-158.ec2.internal NetworkManager[1008]: <info>  [1708721799.4620] manager[0x5556e27a2090]: monitoring kernel firmware directory '/lib/firmware'.
Feb 23 20:56:39 ip-10-0-1-158.ec2.internal NetworkManager[1008]: <info>  [1708721799.4650] hostname: hostname: using hostnamed
Feb 23 20:56:39 ip-10-0-1-158.ec2.internal NetworkManager[1008]: <info>  [1708721799.4651] hostname: static hostname changed from (none) to "ip-10-0-1-158.ec2.internal"
Feb 23 20:56:39 ip-10-0-1-158.ec2.internal NetworkManager[1008]: <info>  [1708721799.4654] dns-mgr: init: dns=default,systemd-resolved rc-manager=symlink
Feb 23 20:56:39 ip-10-0-1-158.ec2.internal NetworkManager[1008]: <info>  [1708721799.6221] Loaded device plugin: NMAtmManager (/usr/lib64/NetworkManager/1.40.0-5.el8_7/lib>
Feb 23 20:56:39 ip-10-0-1-158.ec2.internal NetworkManager[1008]: <info>  [1708721799.6257] Loaded device plugin: NMTeamFactory (/usr/lib64/NetworkManager/1.40.0-5.el8_7/li>
Feb 23 20:56:39 ip-10-0-1-158.ec2.internal NetworkManager[1008]: <info>  [1708721799.7373] Loaded device plugin: NMWifiFactory (/usr/lib64/NetworkManager/1.40.0-5.el8_7/li>
Feb 23 20:56:39 ip-10-0-1-158.ec2.internal NetworkManager[1008]: <info>  [1708721799.7374] manager: rfkill: Wi-Fi enabled by radio killswitch; enabled by state file
```


```
cloud_user@server1: ~ $ grep ONBOOT /etc/sysconfig/network-scripts/ifcfg-eth*
/etc/sysconfig/network-scripts/ifcfg-eth0:ONBOOT=yes
/etc/sysconfig/network-scripts/ifcfg-eth1:ONBOOT=yes
```































