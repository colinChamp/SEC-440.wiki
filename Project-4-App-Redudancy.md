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
u1-colin | ens160 | 10.0.5.200/24
u2-colin | ens160 | 10.0.5.201/24
u3-colin | ens160 | 10.0.5.202/24
uVRRP | LAN | 10.0.5.205/24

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
rule 11 {
     description WIKIJS
     destination {
         port 8080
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

frontend wikijs
    bind 10.0.6.10:8080
    mode tcp
    default_backend wikijs-back

backend wikijs-back
    balance roundrobin
        server web01 10.0.5.100:8080
        server web02 10.0.5.101:8080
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

frontend wikijs
    bind 10.0.6.10:8080
    mode tcp
    default_backend wikijs-back

backend wikijs-back
    balance roundrobin
        server web01 10.0.5.100:8080
        server web02 10.0.5.101:8080
```
# DB Server config
## u1-colin
### /etc/keepalived/keepalived.conf
```
vrrp_instance VI_2 {
    state MASTER
    interface ens160
    virtual_router_id 52
    priority 255
    virtual_ipaddress {
        10.0.5.205/24
    }
}
```
### MariaDB
* `sudo apt update && sudo apt install mariadb`
* `sudo systemctl start mariadb`
* `sudo systemctl enable mariadb`
* Open `/etc/mysql/mariadb.conf.d/50-server.cnf` in a text editor
* Uncomment `#port = 3306` to look like `port = 3306`
* Comment out `bind-address = 127.0.0.1` to `#bind-address = 127.0.0.1`
* Save and exit
* Open /etc/mysqld/my.cnf
* Add
```
[mariadb]
log-bin
server_id=1
log-basename=master1
binlog-format=mixed
```
* Save and exit
* `sudo systemctl restart mariadb`
* `mysql -u root -p -h localhost`, password is blank by default
* `CREATE DATABASE WIKIJS;`
* `CREATE USER 'wikiuser'@'%' IDENTIFIED BY 'password';`
* `GRANT ALL PRIVILEGES ON WIKIJS.* TO wikiuser;`
#### Master specific configs
* `CREATE USER 'replication_user'@'%' IDENTIFIED BY 'bigs3cret';`
* `GRANT REPLICATION SLAVE ON *.* TO 'replication_user'@'%';`
* `EXIT;`
* `mysqldump WIKIJS > wikidump.sql`
* `scp wikidump.sql champuser@10.0.5.201:/home/champuser`
* `scp wikidump.sql champuser@10.0.5.202:/home/champuser`

## u2-colin
### /etc/keepalived/keepalived.conf
```
vrrp_instance VI_2 {
    state BACKUP
    interface ens160
    virtual_router_id 52
    priority 254
    virtual_ipaddress {
        10.0.5.205/24
    }
}
```
### /etc/sysctl.conf
```
net.ipv4.ip_nonlocal_bind=1
```
Restarted with sudo sysctl -p
### MariaDB
* `sudo apt update && sudo apt install mariadb`
* `sudo systemctl start mariadb`
* `sudo systemctl enable mariadb`
* Open `/etc/mysql/mariadb.conf.d/50-server.cnf` in a text editor
* Uncomment `#port = 3306` to look like `port = 3306`
* Comment out `bind-address = 127.0.0.1` to `#bind-address = 127.0.0.1`
* Add line `server_id = 2` anywhere under `[mysqld]`
* Save and exit
* `sudo systemctl restart mariadb`
* `mysql -u root -p -h localhost`, password is blank by default
* `CREATE DATABASE WIKIJS;`
* `CREATE USER 'wikiuser'@'%' IDENTIFIED BY 'password';`
* `GRANT ALL PRIVILEGES ON WIKIJS.* TO wikiuser;`
* `EXIT;`

#### Clone specific configs
* At this point make sure the wikidump.sql from u1 is in your working directory
* `mysql WIKIJS < wikidump.sql`
* `mysql -u root -p -h localhost`, password is blank by default
* Configure connection to master
```
CHANGE MASTER TO
  MASTER_HOST='10.0.5.200',
  MASTER_USER='replication_user',
  MASTER_PASSWORD='bigs3cret',
  MASTER_PORT=3306,
  MASTER_LOG_FILE='master1-bin.000001',
  MASTER_LOG_POS=671,
  MASTER_CONNECT_RETRY=10;
```
* `START SLAVE;`
* `SHOW SLAVE STATUS;`, provided not errors in table it worked

## u3-colin
### /etc/keepalived/keepalived.conf
```
vrrp_instance VI_2 {
    state BACKUP
    interface ens160
    virtual_router_id 52
    priority 253
    virtual_ipaddress {
        10.0.5.205/24
    }
}
```
### /etc/sysctl.conf
```
net.ipv4.ip_nonlocal_bind=1
```
Restarted with sudo sysctl -p
### MariaDB
* `sudo apt update && sudo apt install mariadb`
* `sudo systemctl start mariadb`
* `sudo systemctl enable mariadb`
* Open `/etc/mysql/mariadb.conf.d/50-server.cnf` in a text editor
* Uncomment `#port = 3306` to look like `port = 3306`
* Comment out `bind-address = 127.0.0.1` to `#bind-address = 127.0.0.1`
* Add line `server_id = 3` anywhere under `[mysqld]`
* Save and exit
* `sudo systemctl restart mariadb`
* `mysql -u root -p -h localhost`, password is blank by default
* `CREATE DATABASE WIKIJS;`
* `CREATE USER 'wikiuser'@'%' IDENTIFIED BY 'password';`
* `GRANT ALL PRIVILEGES ON WIKIJS.* TO wikiuser;`
* `EXIT;`

#### Clone specific configs
* At this point make sure the wikidump.sql from u1 is in your working directory
* `mysql WIKIJS < wikidump.sql`
* `mysql -u root -p -h localhost`, password is blank by default
* Configure connection to master, note MASTER_LOG_FILE and MASTER_LOG_POS will be different for you, to find those run `SHOW MASTER STATUS;` and note the file name and position
```
CHANGE MASTER TO
  MASTER_HOST='10.0.5.200',
  MASTER_USER='replication_user',
  MASTER_PASSWORD='bigs3cret',
  MASTER_PORT=3306,
  MASTER_LOG_FILE='master1-bin.000001',
  MASTER_LOG_POS=671,
  MASTER_CONNECT_RETRY=10;
```
* `START SLAVE;`
* `SHOW SLAVE STATUS;`, provided not errors in table it worked

# Web server configs
## web01/02-colin
* `sudo apt update && sudo apt install docker`
* `sudo systemctl start docker`
* `sudo systemctl enable docker`
* `docker pull requarks/wiki`
* `docker run -d -p 8080:3000 --name wiki --restart unless-stopped -e "DB_TYPE=mariadb" -e "DB_HOST=10.0.5.205" -e "DB_PORT=3306" -e "DB_USER=wikiuser" -e "DB_PASS=password" -e "DB_NAME=WIKIJS" requarks/wiki:2`
* `docker ps` to check status
* `docker stop wiki` to stop container
* `docker start wiki` to restart container
* `sudo firewall-cmd --add-port=8080/tcp --permanent`
* `sudo firewall-cmd --reload`

# Reflection
This lab was fun for me because it reminded me a lot of the wordpress project from my second semester here at Champlain. Being able to see how much I've learned in a tangible way was super satisfying. I chose wiki.js for a few reasons. One, it had good and easy to read documentation. Two, it supported pretty much all SQL backends equally. And three, it had a docker image. While spinning it up from source would have been fun I went with docker because it's quickly becoming the industry standard and is super portable, and its easy. For my backend I did MariaDB purely because it had the best replication documentation. Throw that together with keepalived and badabing bada boom there's a wikijs server simple as. One fun little bug I ran into during my demo was issues with running my ha-proxy config for wikijs in round robin. By doing this half the time the page wouldn't load and the other half a blank page was cached in my browser so to load the actual webpage I would have to restart my browser. But despite that the page would still technically load so it works as intended on the backend.