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

[Netplan Configuration File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%203%20Files/u1-50-cloud-init.yaml)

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

[Galera Configuration File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%203%20Files/u1-galera.cnf)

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

### keepalived Configuration [Reference](https://tecadmin.net/setup-ip-failover-on-ubuntu-with-keepalived/)

`sudo apt update`

`sudo apt install linux-headers-$(uname -r)`

`sudo apt install -y keepalived`

`sudo vim /etc/keepalived/keepalived.conf`

[KeepAlived Configuration File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%203%20Files/u1-keepalived.conf)

`sudo systemctl enable --now keepalived`

`sudo systemctl start keepalived`

## u2-alexander.marvi
### Network Configuration
Set VSphere Network Interface to LAN-Alexander
`sudo vim /etc/netplan/50-cloud-init.yaml`

[Netplan Configuration File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%203%20Files/u2-50-cloud-init.yaml)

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

[Galera Configuration File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%203%20Files/u2-galera.cnf)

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

[KeepAlived Configuration File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%203%20Files/u2-keepalived.conf)

`sudo systemctl enable --now keepalived`

`sudo systemctl start keepalived`

## u3-alexander.marvi
### Network Configuration
Set VSphere Network Interface to LAN-Alexander
`sudo vim /etc/netplan/50-cloud-init.yaml`

[Netplan Configuration File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%203%20Files/u3-50-cloud-init.yaml)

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

[Galera Configuration File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%203%20Files/u3-50-galera.cnf)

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

[KeepAlived Configuration File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%203%20Files/u3-keepalived.conf)

`sudo systemctl enable --now keepalived`

`sudo systemctl start keepalived`

## web01-alexander
### Install PHP 7.2 [Reference](https://linuxize.com/post/install-php-7-on-centos-7/)
`sudo yum install epel-release yum-utils`

`sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm`

`sudo yum-config-manager --enable remi-php72`

`sudo yum install -y php php-mysqlnd`

### Wordpress Configuration [Reference](https://www.liquidweb.com/kb/how-to-install-wordpress-on-centos-7/)
`sudo setsebool -P httpd_can_network_connect_db on`

`cd /www/var/html`

`wget http://wordpress.org/latest.tar.gz`

`tar -xzvf latest.tar.gz`

`sudo chown -R apache:apache /var/www/html/*`

`cd wordpress`

`cp wp-config-sample.php wp-config.php`

`vim wp-config.php`

[wp-config.php](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%203%20Files/web01-wp-config.php)

`systemctl restart httpd`

## web02-alexander
### Install PHP 7.2 
`sudo yum install epel-release yum-utils`

`sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm`

`sudo yum-config-manager --enable remi-php72`

`sudo yum install -y php php-mysqlnd`

### Wordpress Configuration 
`sudo setsebool -P httpd_can_network_connect_db on`

`cd /www/var/html`

`wget http://wordpress.org/latest.tar.gz`

`tar -xzvf latest.tar.gz`

`sudo chown -R apache:apache /var/www/html/*`

`cd wordpress`

`cp wp-config-sample.php wp-config.php`

`vim wp-config.php`

[wp-config.php](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%203%20Files/web02-wp-config.php)

`systemctl restart httpd`

# Tests Ran
|Box Running Test|Test Description|Commands Ran|
|------------- |------------- |------------- |
|xubuntu-wan|curl vyos virtual ip twice to show roundrobin of wordpress being accessed |curl http://10.0.17.70|
|VSphere|Bring Down web01 Network Adapters|-|
|xubuntu-wan|curl vyos virtual ip twice to show web02 taking over wordpress|curl http://10.0.17.70|
|xubuntu-lan|Create New Post in WordPress|-|
|u1|Check Database for new entry|SELECT post_title FROM wp_posts;|
|u2|Check Database for new entry|SELECT post_title FROM wp_posts;|
|u3|Check Database for new entry|SELECT post_title FROM wp_posts;|

## Demo

https://drive.google.com/file/d/1E9ZHR4-eJpMPWnnPdlbGC6Evi1f_wWVu/view?usp=sharing

# Issues Faced
## WordPress: Database Connection Error
### Problem
When attempting to configure WordPress through the web interface, a "Database Connection Error" would be returned no matter how the mysql/mariadb databases were configured. This was troubleshooted through downloading the maria-client on web01 and connecting manually, which worked, and initially had me change solutions to attempt web.js which did not end up supporting the auto-increment configurations of Galera.

### Solution
SELinux disables http connections to databases by default and it needed to be changed. This was solved by running the command `sudo setsebool -P httpd_can_network_connect_db on` to allow these connections resolving the wordpress error. 

## WordPress: Dyanmic Web Content Won't Load
### Problem
Web Content was not properly loading from WAN within Wordpress because the dynamic content could not load as it was trying to connect to the LAN IP addresses from WAN.

### Solution
While this was investigated for a potential solution with HAProxy, it was determined that there was no viable solution without an overhaul of the entire infrastructure as the dynamic content was hard-coded with the IP addressing of web01 and web02 on the LAN network.