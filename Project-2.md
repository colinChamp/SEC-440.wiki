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
