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
|lan virtual IP|eth0|wan|10.0.17.70|
|wan virtual IP|eth1|lan|10.0.5.1|
|web01|-|lan|10.0.5.100|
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
|22/tcp|web01/02|22/tcp|
|80/tcp|web01/02|80/tcp|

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
https://drive.google.com/file/d/1UwjgTPJNsC4H7XUePCtLnO-Ux__kzglQ/view

# Issues Faced
## Source NAT
### Problem
I was unable to resolve any IP address when trying to connect LAN-WAN
### Solution
Scrolling through SEC-350 documentation, I realized I forgot to configure the Source NAT which would masquarade the IP address of outgoing connection to the WAN.
## DNS Forwarding
### Problem
Regardless of how the vyos box and lan connection were configured, I was unable to connect to champlain.edu, though 8.8.8.8 and any other IP address was able to be resolved. While I knew the cause was DNS, I mis-configured the vyos boxes to listen on 10.0.5.1 (the virtual IP address) as oppose to their true eth1 IP addresses.
### Solution
Change the dns forwarding addresses to support both the virtual IP address and true IP address for each vyos box.
## Connection Refused against Web Server
### Problem
After taking down vyos1, I seemed to be unable to reconnect to the web server over the port forwarding on both ports 80 from the wan network, with a connection refused response, but it would resolve just fine in the lan network.
### Solution
For one reason or another an error was thrown on the web server and it turned off the httpd service, which was not enabled so a reboot did not fix it. Once it was identified that the service was not on the service was enabled and powered up.