# Hosts and IPs
HOST | INTERFACE | ADDRESS | INTERFACE | ADDRESS | INTERFACE | ADDRESS
---- | --------- | ------- | --------- | ------- | --------- | -------
vyos1 | eth0 | 10.0.17.19/24 | eth1 | 10.0.5.2/24 | eth2 | 10.0.6.2/24
vyos2 | eth0 | 10.0.17.59/24 | eth1 | 10.0.5.3/24 | eth2 | 10.0.6.3/24
vyosVRRP | WAN | 10.0.17.79/24 | LAN | 10.0.5.1/24 | OPT | 10.0.6.1/24
xubuntu-wan | eth0 | 10.0.17.39/24
xubuntu-lan | eth0 | 10.0.5.6/24
web01-colin | eth0 | 10.0.5.100/24
web02-colin | eth0 | 10.0.5.101/24
ha1-colin | eth0 | 10.0.6.11/24
ha2-colin | eth0 | 10.0.6.12/24
haVRRP | OPT | 10.0.6.10/24

# vyos configs
## VRRP
```
Name       Interface      VRID  State      Priority
---------  -----------  ------  -------  ---------- 
langroup9  eth1             59  MASTER          100
wangroup9  eth0            159  MASTER          100
optgroup9  eth2            118  MASTER          100
```
## NAT Source
```
rule 10 {
     description LAN
     outbound-interface eth0
     source {
         address 10.0.5.0/24
     }
     translation {
         address masquerade
     }
 }
rule 20 {
     description OPT
     outbound-interface eth0
     source {
         address 10.0.6.0/24
     }
     translation {
         address masquerade
     }
 }

```
## NAT Destination
```
rule 10 {
     description HTTP
     destination {
         port 80
     }
     inbound-interface eth0
     protocol tcp
     translation {
         address 10.0.6.10
     }
 }
 rule 20 {
     description SSH
     destination {
         port 2022
     }
     inbound-interface eth0
     protocol tcp
     translation {
         address 10.0.5.100
         port 22
     }
 }
```
## Protocols Static
```
route 0.0.0.0/0 {
     next-hop 10.0.17.2 {
     }
 }
```
## DNS Forwarding
```
 forwarding {
     allow-from 10.0.5.0/24
     allow-from 10.0.6.0/24
     listen-address 10.0.5.1
     listen-address 10.0.6.1
 }
```
# HAProxy Servers Config
## ha1-colin
### /etc/haproxy/haproxy.cfg
```
frontend www-http
    bind 10.0.6.10:80
    mode tcp
    default_backend www-http-back

backend www-http-back
    balance roundrobin
        server web01 10.0.5.100:80
        server web02 10.0.5.101:80
```
### /etc/keepalived/keeplived/conf
```
vrrp_instance VI_1 {
    state MASTER
    interface ens160
    virtual_router_id 51
    priority 255
    virtual_ipaddress {
        10.0.6.10/24
    }
}
```
## ha2-colin
### /etc/haproxy/haproxy.cfg
```
frontend www-http
    bind 10.0.6.10:80
    mode tcp
    default_backend www-http-back

backend www-http-back
    balance roundrobin
        server web01 10.0.5.100:80
        server web02 10.0.5.101:80
```
### /etc/keepalived/keeplived/conf
```
vrrp_instance VI_1 {
    state BACKUP
    interface ens160
    virtual_router_id 51
    priority 254
    virtual_ipaddress {
        10.0.6.10/24
    }
}
```
### /etc/sysctl.conf
```
net.ipv4.ip_nonlocal_bind=1
```
Restarted with sudo sysctl -p

# Reflection
Honestly this lab was super exciting for me as I self host a website and am always curious to learn more about availability. Keepalive Daemon also seems to be something that might be crucial for larger networks and frankly I'm kind of upset this is the first I've heard about it. Not only is it dumb easy to setup but it seems extremely flexible and easy to automate. The only part of this lab I really struggled with was HAProxy and IP binding. While it makes sense why the service can't bond to a non-local IP I was hoping it would just work. As for netplan I prefer config files to automated services a lot of the time because of customization, additionally my home hypervisor is proxmox, which is Debian based, so I have some experience with it already. 