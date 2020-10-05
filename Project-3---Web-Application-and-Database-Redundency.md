## Network Assignments
|Name | Interface | Network |IP Address|
| ------------- | ------------- |------------- | ------------- |
|vyos1 |eth0|wan|10.0.17.10|
|vyos1 |eth1|lan|10.0.5.2/24|
|vyos1 |eth2|opt|10.0.6.2/24|
|xubuntu-wan|-|wan|10.0.17.30|
|vyos2 |eth0|wan|10.0.17.50|
|vyos2 |eth1|lan|10.0.5.3/24|
|vyos2 |eth2|opt|10.0.6.3/24|
|wan virtual IP|eth0|wan|10.0.17.70|
|lan virtual IP|eth1|lan|10.0.5.1|
|opt virtual IP|eth2|opt|10.0.6.1|
|web01|-|lan|10.0.5.100|
|web02|-|lan|10.0.5.101|
|ha01|-|opt|10.0.6.11|
|ha02|-|opt|10.0.6.12|
|ha virtual IP|-|opt|10.0.6.10|
|xubuntu-lan|-|lan|10.0.5.6|
|ad1|-|lan|10.0.5.5|
|wks1|-|lan|range(.150-.200)|
|fs1|-|lan|10.0.5.7|
|u1-3 Virtual IP|-|lan|10.0.5.150|
|u1|-|lan|10.0.5.50|
|u2|-|lan|10.0.5.51|
|u3|-|lan|10.0.5.52|

## VRRP Group Designations
|VRRP Group Name|Interface|VRID|
| ------------- | ------------- |------------- | 
|wangroup0|eth0|150|
|langroup0|eth1|160|
|optgroup0|eth2|170|

## Port Forwarding on vyosX(WAN) TCP/Port
|Source Port|Destination Machine|Destination Port|
|------------- |------------- |------------- |
|22/tcp|web01 (10.0.5.100)|22/tcp|
|80/tcp| ha virtual ip (10.0.6.1)|80/tcp|

## Network Ranges for Other Networks
|Network Name|Network Range|
|------------- |------------- |
|OPT|10.0.6.0/24|
|LAN|10.0.5.0/24|
|DMZ|10.0.4.0/24|

# Configuration
## u1-alexander.marvi
### Network Configuration
Set VSphere Network Interface to LAN-Alexander
`sudo vim /etc/netplan/50-cloud-init.yaml`

[Netplan Configuration File]()

`sudo netplan apply`

### Database Configuration [Reference](https://computingforgeeks.com/how-to-setup-mariadb-galera-cluster-on-ubuntu-with-haproxy/)

`sudo apt-get install software-properties-common`

`sudo apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xF1656F24C74CD1D8`

`sudo add-apt-repository "deb [arch=amd64,arm64,ppc64el] http://mariadb.mirror.liquidtelecom.com/repo/10.4/ubuntu $(lsb_release -cs) main"`

`sudo apt update`

`sudo apt -y install mariadb-server mariadb-client`

`sudo vim /etc/mysql/mariadb.cnf`

Uncomment the 2 following lines:
* character-set-server = utf8
* character_set_server = utf8

`vim /etc/mysql/mariadb.conf.d/galera.cnf`

[Galera Configuration File]()

Stop MariaDB on all 3 Boxes

`sudo systemctl stop mariadb`

`galera_new_cluster`

Validate that it was added to the cluster

`mysql -u root -p -e "show status like 'wsrep_cluster_size'"`

`mysql -u root -p`
* `CREATE DATABASE wiki`
* `CREATE USER 'wikiuser'@'10.0.5.100' IDENTIFIED BY '<INSERT PASSWORD>';`
* `GRANT ALL ON wiki.* TO 'wikiuser'@'10.0.5.100' IDENTIFIED BY '<INSERT PASSWORD>';`
* `CREATE USER 'wikiuser'@'10.0.5.101' IDENTIFIED BY '<INSERT PASSWORD>';`
* `GRANT ALL ON wiki.* TO 'wikiuser'@'10.0.5.101' IDENTIFIED BY '<INSERT PASSWORD>';`
* `FLUSH PRIVILEGES;`
* `EXIT;`

### keepalived Configuration

`sudo apt update`

`sudo apt install linux-headers-$(uname -r)`

`sudo apt install -y keepalived`

`sudo vim /etc/keepalived/keepalived.conf`

[KeepAlived Configuration File]()

`sudo systemctl enable --now keepalived`

`sudo systemctl start keepalived`

## u2-alexander.marvi
### Network Configuration
Set VSphere Network Interface to LAN-Alexander
`sudo vim /etc/netplan/50-cloud-init.yaml`

[Netplan Configuration File]()

`sudo netplan apply`
### Database Configuration

`sudo apt-get install software-properties-common`

`sudo apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xF1656F24C74CD1D8`

`sudo add-apt-repository "deb [arch=amd64,arm64,ppc64el] http://mariadb.mirror.liquidtelecom.com/repo/10.4/ubuntu $(lsb_release -cs) main"`

`sudo apt update`

`sudo apt -y install mariadb-server mariadb-client`

`sudo vim /etc/mysql/mariadb.cnf`

Uncomment the 2 following lines:
* character-set-server = utf8
* character_set_server = utf8

`vim /etc/mysql/mariadb.conf.d/galera.cnf`

[Galera Configuration File]()

Stop MariaDB on all 3 Boxes 

`sudo systemctl stop mariadb`

Once u1 is validated, restart mariadb

`sudo systemctl start mariadb`

Validate that the box was added to the cluster

`mysql -u root -p -e "show status like 'wsrep_cluster_size'"`

### keepalived Configuration

`sudo apt update`

`sudo apt install linux-headers-$(uname -r)`

`sudo apt install -y keepalived`

`sudo vim /etc/keepalived/keepalived.conf`

[KeepAlived Configuration File]()

`sudo systemctl enable --now keepalived`

`sudo systemctl start keepalived`

## u3-alexander.marvi
### Network Configuration
Set VSphere Network Interface to LAN-Alexander
`sudo vim /etc/netplan/50-cloud-init.yaml`

[Netplan Configuration File]()

`sudo netplan apply`

### Database Configuration

`sudo apt-get install software-properties-common`

`sudo apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xF1656F24C74CD1D8`

`sudo add-apt-repository "deb [arch=amd64,arm64,ppc64el] http://mariadb.mirror.liquidtelecom.com/repo/10.4/ubuntu $(lsb_release -cs) main"`

`sudo apt update`

`sudo apt -y install mariadb-server mariadb-client`

`sudo vim /etc/mysql/mariadb.cnf`

Uncomment the 2 following lines:
* character-set-server = utf8
* character_set_server = utf8

`vim /etc/mysql/mariadb.conf.d/galera.cnf`

[Galera Configuration File]()

Stop MariaDB on all 3 Boxes 

`sudo systemctl stop mariadb`

Once u1 is validated, restart mariadb

`sudo systemctl start mariadb`

Validate that the box was added to the cluster

`mysql -u root -p -e "show status like 'wsrep_cluster_size'"`

### keepalived Configuration

`sudo apt update`

`sudo apt install linux-headers-$(uname -r)`

`sudo apt install -y keepalived`

`sudo vim /etc/keepalived/keepalived.conf`

[KeepAlived Configuration File]()

`sudo systemctl enable --now keepalived`

`sudo systemctl start keepalived`


## web01-alexander
### Wordpress Configuration

## web02-alexander
### Wordpress Configuration



### Keepalived Installation and Configuration
The configuration was tweaked based on the following Guide: [Highly Available HAProxy with Keepalived](https://kifarunix.com/configure-highly-available-haproxy-with-keepalived-on-ubuntu-20-04/)

`sudo apt update`

`sudo apt install linux-headers-$(uname -r)`

`sudo apt install -y keepalived`

`sudo vim /etc/keepalived/keepalived.conf`

[KeepAlived Configuration File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%202%20Files/ha1-keepalived.conf)

`sudo systemctl enable --now keepalived`

`sudo systemctl start keepalived`

### HAProxy Installation and Configuration

`sudo apt install -y haproxy`

`sudo vim /etc/haproxy/haproxy.cfg`

[HAProxy Configuration File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%202%20Files/ha1-haproxy.cfg)

Verification of Configuration File
`haproxy -f /etc/haproxy/haproxy.cfg -c -V`

The Following Configuration is necessary to allow linux services to bind to sockets for IP addresses they currently don't have. If this is not done, HAProxy will fail to start on the secondary proxy when the primary has HAProxy already running. [Further Explanation](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/load_balancer_administration/s1-initial-setup-forwarding-vsa)

`sudo vim /etc/sysctl.conf`
* net.ipv4.ip_nonlocal_bind=1

`reboot`

## ha2-alexander
### Network Configuration
Set VSphere Network Interface to OPT-Alexander

`sudo vim /etc/netplan/50-cloud-init.yaml`

[Netplan Configuration File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%202%20Files/ha2-50-cloud-init.yaml)

`sudo netplan apply`

### Keepalived Installation and Configuration
The configuration was tweaked based on the following Guide: [Highly Available HAProxy with Keepalived](https://kifarunix.com/configure-highly-available-haproxy-with-keepalived-on-ubuntu-20-04/)

`sudo apt update`

`sudo apt install linux-headers-$(uname -r)`

`sudo apt install -y keepalived`

`sudo vim /etc/keepalived/keepalived.conf`

[KeepAlived Configuration File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%202%20Files/ha2-keepalived.conf)

`sudo systemctl enable --now keepalived`

`sudo systemctl start keepalived`

### HAProxy Installation and Configuration

`sudo apt install -y haproxy`

`sudo vim /etc/haproxy/haproxy.cfg`

[HAProxy Configuration File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%202%20Files/ha2-haproxy.cfg)

Verification of Configuration File
`haproxy -f /etc/haproxy/haproxy.cfg -c -V`

The Following Configuration is necessary to allow linux services to bind to sockets for IP addresses they currently don't have. If this is not done, HAProxy will fail to start on the secondary proxy when the primary has HAProxy already running. [Further Explanation](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/load_balancer_administration/s1-initial-setup-forwarding-vsa)

`sudo vim /etc/sysctl.conf`
* net.ipv4.ip_nonlocal_bind=1

`reboot`

# Tests Ran
|Box Running Test|Test Description|Commands Ran|
|------------- |------------- |------------- |
|xubuntu-wan|curl vyos virtual ip twice to show roundrobin |curl http://10.0.17.70|
|VSphere|Bring Down Vyos1 Network Adapters|-|
|xubuntu-wan|curl vyos virtual ip twice to show vyos02 taking over|curl http://10.0.17.70|
|VSphere|Bring Down web01 Network Adapters|-|
|xubuntu-wan|curl vyos virtual ip twice to show web02 taking over|curl http://10.0.17.70|
|VSphere|Bring Down ha01 Network Adapters|-|
|xubuntu-wan|curl vyos virtual ip twice to show ha02 taking over|curl http://10.0.17.70|

## Demo


# Issues Faced
