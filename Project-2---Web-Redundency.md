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
[Vyos 1 Configuration Boot File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%201%20Files/vyos1-config.boot)

## vyos2-alexander.marvi
[Vyos 2 Configuration Boot File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%201%20Files/vyos2-config.boot)

## web01-alexander.marvi
### Network Configuration
nmtui
* Address: 10.0.5.100/24
* Gateway: 10.0.5.1
* DNS Servers: 10.0.5.1

systemctl restart NetworkManager

### MFA Configuration (Duo)
Create an account on Duo's admin panel
* https://admin.duosecurity.com/login?next=%2F

Install Dependencies
* yum install openssl-devel
* yum groupinstall "Development Tools"

Install and Compile Duo
* wget https://dl.duosecurity.com/duo_unix-latest.tar.gz
* tar zxf duo_unix-latest.tar.gz
* cd duo_unix-1.11.4
* ./configure --prefix=/usr && make && sudo make install

Fill out Integration Key(ikey), Secret Key, and API Hostname in login_duo.conf
[Duo Login Configuration File (Sanitized of Creds)](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%201%20Files/web01-login_duo.conf)

Register the phone to web01 by following the link provided with the following command
* /usr/sbin/login_duo

Add the following line to sshd_config to force MFA
* ForceCommand /usr/sbin/login_duo

### SSHD Configuration
Disabled RootLogin and Forced Duo to Run whenever a login attempt is made
[SSH Configuration File](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%201%20Files/web01-sshd_config)

Create a new user as an alternative login to root since it was disabled
* useradd alex
* passwd alex

### Web Server Configuration
* yum install -y httpd
* systemctl enable httpd
* systemctl start httpd

## xbuntu-wan-alexander.marvi
### Network Configuration
nmtui
* IP Address: 10.0.17.30
* Gateway: 10.0.17.2
* DNS Server: 10.0.17.2

systemctl restart NetworkManager
## xubuntu-lan-alexander.marvi
### Network Configuration
nmtui
* IP Address: 10.0.5.6
* Gateway: 10.0.5.1
* DNS Server: 10.0.5.1

systemctl restart NetworkManager
# Tests Ran
|Box Running Test|Test Description|Commands Ran|
|------------- |------------- |------------- |
|xubuntu-wan|curl eth0 on vyos1 (should work when primary in vrrp group)|curl http://10.0.17.10|
|xubuntu-wan|curl eth0 on vyos2 (should fail as secondary in vrrp group)|curl http://10.0.17.50|
|xubuntu-wan|curl eth0 on vrrp (should work regardless of vyos1 or vyos2 being down)|curl http://10.0.17.70|
|xubuntu-wan|Examine local arp table for vrrp pointing to active vyos box (Intially vyos1)|arp -a|
|xubuntu-wan|SSH into web01 via port forward on vrrp (Will prompt for Duo MFA Push Notification)|ssh alex@10.0.17.70|
|xubuntu-lan|Examine arp tables to determine the gateway matches the primary vyos MAC address|arp -a|
|xubuntu-lan|Run tracepath to examine physical route and see vyos1 routing to champlain.edu|tracepath -m 3 champlain.edu|
|VSphere|Takedown Vyos1 to have vyos2 take over the virtual routing|-|
|xubuntu-wan|curl eth0 on vyos1 (should fail as it is not currently active)|curl http://10.0.17.10|
|xubuntu-wan|curl eth0 on vyos2 (should work when primary in vrrp group)|curl http://10.0.17.50|
|xubuntu-wan|curl eth0 on vrrp (should still work regardless of vyos1 or vyos2 being down)|curl http://10.0.17.70|
|xubuntu-wan|Examine local arp table for vrrp pointing to active vyos box (vyos2)|arp -a|
|xubuntu-lan|Examine arp tables to determine the gateway matches the primary vyos MAC address|arp -a|
|xubuntu-lan|Run tracepath to examine physical route and see vyos2 routing to champlain.edu|tracepath -m 3 champlain.edu|

## Demo
<Insert>

# Issues Faced
## <Insert>
### Problem
### Solution