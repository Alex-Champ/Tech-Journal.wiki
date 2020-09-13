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


## vyos2-alexander.marvi


## web01-alexander.marvi
### Network Configuration
nmtui
- Address: 10.0.5.100/24
- Gateway: 10.0.5.1
- DNS Servers: 10.0.5.1
systemctl restart NetworkManager

### MFA Configuration (Duo)


### SSHD Configuration

useradd alex
passwd alex
### Web Server Configuration


## xbuntu-wan-alexander.marvi
### Network Configuration

## xubuntu-lan-alexander.marvi
### Network Configuration

# Tests Ran
|Box Running Test|Test Description|Commands Ran|
|------------- |------------- |------------- |
|xubuntu-wan-alexander.marvi||
|xubuntu-wan-alexander.marvi||
|xubuntu-wan-alexander.marvi||
|xubuntu-wan-alexander.marvi||
|xubuntu-wan-alexander.marvi||
|xubuntu-lan-alexander.marvi||
|xubuntu-lan-alexander.marvi||
|VSphere||
|xubuntu-lan-alexander.marvi||
|xubuntu-lan-alexander.marvi||

## Demo
https://drive.google.com/file/d/1UwjgTPJNsC4H7XUePCtLnO-Ux__kzglQ/view
# Issues Faced
