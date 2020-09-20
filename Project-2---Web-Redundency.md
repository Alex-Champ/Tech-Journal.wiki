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
## vyos1-alexander.marvi
[Vyos 1 Configuration Boot File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%202%20Files/vyos1-config.boot)

## vyos2-alexander.marvi
[Vyos 2 Configuration Boot File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%202%20Files/vyos2-config.boot)

## web01-alexander.marvi
### Setup Apache Webpage and Hostname
`nmtui`
* Hostname: web01-alexander

`vim /var/www/html/index.html/index.html`
* web01-alexander

`reboot`

## web02-alexander
### Network Configuration
Set VSphere Network Interface to LAN-Alexander

`nmtui`
* IP Address: 10.0.17.30
* Gateway: 10.0.17.2
* DNS Server: 10.0.17.2
* Hostname: web02-alexander

`reboot`

### Setup Apache Webpage

`yum install -y httpd`

`sudo systemctl enable httpd`

`vim /var/www/html/index.html/index.html`
* web02-alexander

`firewall-cmd --permanent --add-port=80/tcp`

`firewall-cmd --reload `

`reboot`

## ha1-alexander
### Network Configuration
Set VSphere Network Interface to OPT-Alexander

`sudo vim /etc/netplan/50-cloud-init.yaml`

[Netplan Configuration File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%202%20Files/ha1-50-cloud-init.yaml)

`sudo netplan apply`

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
https://drive.google.com/file/d/1cfnmtg8bqX_LZEwk-BNLovJfx7Kma2yK/view

# Issues Faced
## Bound two different pieces (Stats and frontend) of HAProxy both to 10.0.6.10:80
### Problem
When trying to reach out to the web servers on the Xubuntu-wan box, I would receive 503 service unavailable errors at seemingly random times with greater chances of failure if sent fast. Upon investigation, using the command `netstat -tulpn | grep 80` I was able to deduce HAProxy was listening on port 80 on the same virtual IP address twice at the same time.

### Solution
Changing the configurations in haproxy.cfg, I was able to reassigned the stat listener to 10.0.6.x:80 depending on the local IP address of the ha-0x box, so each box only listened on the correct socket once.

## Secondary instance of HAProxy crashing on launch if the Primary instance was already on.
### Problem
When trying to launch any instance of both HAProxy services across the two high availability boxes, the second instance that was commanded to boot up would always fail. This was found to be because, by default, linux doesn't allow services to bind to sockets which the IP address does not exist for locally.

### Solution
Going into the `/etc/sysctl.conf` the line `net.ipv4.ip_nonlocal_bind=1` could be added so even if the virtual ip address was not currently assigned to the box trying to start HAProxy, it would successfully launch and take over when the master is shut down.