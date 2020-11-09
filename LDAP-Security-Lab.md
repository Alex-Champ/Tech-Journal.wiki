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

Create Client Certificate by writing [requests.inf](https://github.com/Alex-Champ/Tech-Journal/blob/master/LDAP%20Security%20Lab%20Files/requests.inf) then running the following command
* `certreq -new request.inf client.csr`

### xubuntu-lan

Create [v3text.txt](https://github.com/Alex-Champ/Tech-Journal/blob/master/LDAP%20Security%20Lab%20Files/v3ext.txt)

Generate the Client Certificate 
* `openssl x509 -req -days 3650 -in client.csr -CA ca.crt -CAkey ca.key -extfile v3ext.txt -set_serial 01 -out client.crt`

Verify that the client certificate generated is valid
* `openssl x509 -in client.crt -text`
* `scp client.crt alexander.marvi-adm@10.0.5.5:C:\Users\alexander.marvi-adm\Downloads`

### ad01-alexander@alexander[.]local

Import Client Certificate
* `certreq -accept client.crt`

Create [ldap-renewservercert.txt](https://github.com/Alex-Champ/Tech-Journal/blob/master/LDAP%20Security%20Lab%20Files/ldap-renewservercert.txt) 

Reload the active directory SSL Certificate
* `ldifde -i -f ldap-renewservercert.txt`

## Installing and Configuring Apache Directory Studio [Website](https://directory.apache.org/studio/)

Visit and install the Linux version of Apache Directory Studio [Download](https://directory.apache.org/studio/download/download-linux.html)

Launch the Program from the terminal
* `./ApacheDirectoryStudio`

Select LDAP -> New LDAP Connection and fill in the following details

Page 1:
- Hostname: ad01-alexander@alexander[.]local
- Port: 636
- Encryption Method SSL Encryption
    - Add client.crt through the Certificate Validation Link

Page 2:
- Bind DN or user: alexander.marvi-adm
- Password: <Insert User Passworda>

Page 3-5:

Default Configurations -> Finish


# Tests Ran
|Box Running Test|Test Description|Commands Ran|
|------------- |------------- |------------- |
|xubuntu-lan|Start Wireshark Capture|-|
|xubuntu-lan|Connect to LDAP over port 389/tcp|-|
|xubuntu-lan|Connect to LDAPS over port 636/tcp|-|
|xubuntu-lan|Compare the transparency of passwords across each connection|-|

## Demo
https://drive.google.com/file/d/19nabrQRAl2iJEJ7-sPK98DHbpqd58CHf/view


# Issues Faced
## LDAP is a default component of ADDS
### Problem

When attempting to create a new instance of LDAP on ad01-alexander@alexander[.]local, the ports 389 and 636 were not able to be assigned to the new instance, because they were already in use.

### Solution [Reference](https://serverfault.com/questions/294191/is-my-ad-already-an-ldap-server)

Upon further research it was found that ADDS instantly spins up its own instance of LDAP which was using those ports. This simplified the whole lab as a new instance did not even have to be created.

