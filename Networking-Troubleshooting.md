


# Linux Networking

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
