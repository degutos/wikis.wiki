# OpenVpn

## Installing and setting up OpenVpn

```
[root@ip-10-0-1-10 ~]# yum install -y epel-release
[root@ip-10-0-1-10 ~]# yum install -y openvpn
```

### Enabling firewall for OpenVpn

- OpenVpn uses port 1194 udp as default, but it can be used tcp

```
[root@ip-10-0-1-10 ~]# firewall-cmd --permanent --add-port=1194/tcp
success
[root@ip-10-0-1-10 ~]# firewall-cmd --permanent --add-masquerade
success
[root@ip-10-0-1-10 ~]# firewall-cmd --reload
success
```

### Setting up rsa files and keys

```
[root@ip-10-0-1-10 ~]# yum install -y easy-rsa

[root@ip-10-0-1-10 ~]# mkdir /etc/openvpn/easy-rsa

[root@ip-10-0-1-10 easy-rsa]# PATH=$PATH:/usr/share/easy-rsa/3.0.3/

[root@ip-10-0-1-10 easy-rsa]# easyrsa init-pki

[root@ip-10-0-1-10 easy-rsa]# easyrsa build-ca

- Provide a PEM pass phrase

[root@ip-10-0-1-10 easy-rsa]# easyrsa gen-dh

[root@ip-10-0-1-10 easy-rsa]# easyrsa gen-req server nopass

[root@ip-10-0-1-10 easy-rsa]# easyrsa sign-req server server

- Enter with yes and then with your password created on ca file

[root@ip-10-0-1-10 easy-rsa]# easyrsa gen-req client nopass

[root@ip-10-0-1-10 easy-rsa]# easyrsa sign-req client client

- Enter with yes and then with your password created on ca file

[root@ip-10-0-1-10 easy-rsa]# cd /etc/openvpn/

[root@ip-10-0-1-10 openvpn]# openvpn --genkey --secret pfs.key
```

### Setting up server.conf

```
[root@ip-10-0-1-10 openvpn]# vim server.conf
```

```
port 1194
proto tcp
dev tun
ca /etc/openvpn/easy-rsa/pki/ca.crt
cert /etc/openvpn/easy-rsa/pki/issued/server.crt
key /etc/openvpn/easy-rsa/pki/private/server.key
dh /etc/openvpn/easy-rsa/pki/dh.pem
topology subnet
cipher AES-256-CBC
auth SHA512
server 10.8.0.0 255.255.255.0
push "redirect-gateway def1 bypass-dhcp"
push "dhcp-option DNS 8.8.8.8"
push "dhcp-option DNS 8.8.4.4"
ifconfig-pool-persist ipp.txt
keepalive 10 120
comp-lzo
persist-key
persist-tun
status openvpn-status.log
log-append openvpn.log
verb 3
tls-server
tls-auth /etc/openvpn/pfs.key
```

### Starting OpenVpn and checking dev tun

```
[root@ip-10-0-1-10 openvpn]# systemctl enable --now openvpn@server.service

[root@ip-10-0-1-10 openvpn]# ip a show tun0
3: tun0: <POINTOPOINT,MULTICAST,NOARP,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UNKNOWN qlen 100
    link/none
    inet 10.8.0.1/24 brd 10.8.0.255 scope global tun0
       valid_lft forever preferred_lft forever
    inet6 fe80::be0a:e12a:bcf0:6cb3/64 scope link flags 800
       valid_lft forever preferred_lft forever
```
