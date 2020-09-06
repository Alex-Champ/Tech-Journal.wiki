## Network Assignments
|Name/Interface (Location)|IP Address|
| ------------- | ------------- |
|vyos1-eth0 (wan)|10.0.17.10|
|vyos1-eth1/eth2 (lan)|10.0.5.2/24|
|xubuntu-wan (wan)|10.0.17.30|
|vyos2-eth0 (wan)|10.0.17.50|
|vyos2-eth1/eth2 (lan)|10.0.5.3/24|
|Virtual IP (wan)|10.0.17.70|
|web01 (lan)|10.0.5.100|
|xubuntu-lan (lan)|10.0.5.6|
|ad1 (lan)|10.0.5.5|
|wks1 (lan)|range(.150-.200)|
|fs1 (lan)|10.0.5.7|
|vrid for vyos-eth0 (if used)|150|
|vrrp group for vyos-eth0 (if used)|wangroup0|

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
# Issues Faced
