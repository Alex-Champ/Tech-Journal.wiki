## Network Assignments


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
|Host Computer|Visit AWS Instance of Wordpress using the HTTPS protocol|https://ec2-3-88-28-219.compute-1.amazonaws.com|
|Host Computer|Log In to WordPress Using the Discord OAuth Connection|-|
|Host Computer|Find Client ID for Discord when choosing to Log In with it|Look at Network Developer Tools|
|Host Computer|

## Demo
https://drive.google.com/file/d/1IzyT_nw2Y8MwbK8Q1d2wJesQAAsVfN-F/view


# Issues Faced
## <Insert Here>
### Problem
### Solution