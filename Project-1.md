# Hosts and IPs
HOST | INTERFACE | ADDRESS | INTERFACE | ADDRESS
---- | --------- | ------- | --------- | -------
vyos1 | eth0 | 10.0.17.19/24 | eth1 | 10.0.5.2/24
vyos2 | eth0 | 10.0.17.59/24 | eth1 | 10.0.5.3/24
vyosVRRP | WAN | 10.0.17.79/24 | LAN | 10.0.5.1/24
xubuntu-wan | eth0 | 10.0.17.39/24
xubuntu-lan | eth0 | 10.0.5.6/24
web01-colin | eth0 | 10.0.5.100/24

# vyos configs
## VRRP
```
Name       Interface      VRID  State      Priority
---------  -----------  ------  -------  ---------- 
langroup9  eth1             59  MASTER          100
wangroup9  eth0            159  MASTER          100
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
         address 10.0.5.100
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
     listen-address 10.0.5.1
 }
```
# web01 configs
## SSH Changes
```
PermitRootLogin no
Match User colin
	AuthenticationMethods publickey,password
```

# Reflection
Honestly this lab was easier than I expected and I only had one real hiccup. That being when I specified the destination address on my NAT Destination rules it would try and force firefox to use https and not allow access. I think this might have just been some misunderstanding of DNAT on my part but it slowed me down for a few minutes. Thankfully my homelab uses this same version of VYOS so I just looked at my DNAT configs on that and noticed the disparity. Other than that this is a cool lab, I knew things like VRRP were crucial to high availability but I always expected them to be a bit more of a hassle. Other than that fairly standard VYOS and CentOS stuff so nothing I can't handle. Looking forward to seeing what else we get to setup.