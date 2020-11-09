## Network Assignments
|Name | Interface | Network |IP Address|
| ------------- | ------------- |------------- | ------------- |
|vyos1 |eth0|wan|10.0.17.10|
|vyos1 |eth1|lan|10.0.5.2/24|
|vyos1 |eth2|opt|10.0.6.2/24|
|xubuntu-wan|-|wan|10.0.17.30|
|web01|-|lan|10.0.5.100|
|xubuntu-lan|-|lan|10.0.5.6|
|ad01-alexander|-|lan|10.0.5.5|
|wks1|-|lan|range(.150-.200)|
|fs1|-|lan|10.0.5.7|

## Network Ranges for Other Networks
|Network Name|Network Range|
|------------- |------------- |
|OPT|10.0.6.0/24|
|LAN|10.0.5.0/24|
|DMZ|10.0.4.0/24|

# Configuration

## Configuring LDAPS [Reference](https://bl.ocks.org/magnetikonline/0ccdabfec58eb1929c997d22e7341e45)

In this build, Active Directory Domain Services is installed on the domain controller (ad01-alexander), it is therefore implied that the default implementation of LDAP is present on that machine.

### xubuntu-lan

Create the Root Certificate 
* `openssl genrsa -aes256 -out ca.key 4096`
* `openssl req -new -x509 -days 3650 -key ca.key -out ca.crt`
* `scp ca.crt alexander.marvi-adm@10.0.5.5:C:\Users\alexander.marvi-adm\Downloads`


### ad01-alexander@alexander[.]local (ADDS Installed)

Import Root Certificate
* `Manage Computer Certificates -> Trusted Root Certification Authorities\Certificates`

Create Client Certificate by writing [requests.inf]__________________________ then running the following command
* `certreq -new request.inf client.csr`

### xubuntu-lan

Create [v3text.txt]_______________

Generate the Client Certificate 
* `openssl x509 -req -days 3650 -in client.csr -CA ca.crt -CAkey ca.key -extfile v3ext.txt -set_serial 01 -out client.crt`

Verify that the client certificate generated is valid
* `openssl x509 -in client.crt -text`
* `scp client.crt alexander.marvi-adm@10.0.5.5:C:\Users\alexander.marvi-adm\Downloads`

### ad01-alexander@alexander[.]local

Import Client Certificate
* `certreq -accept client.crt`

Create ldap-renewservercert.txt__________________________ 

Reload the active directory SSL Certificate
* `ldifde -i -f ldap-renewservercert.txt`

## Installing and Configuring 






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



# Issues Faced
## LDAP is a default component of ADDS
### Problem


### Solution
https://serverfault.com/questions/294191/is-my-ad-already-an-ldap-server

