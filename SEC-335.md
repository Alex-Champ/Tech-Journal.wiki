# Reconnaissance

## Tools and Commands

### NMAP

**Usage**

A network scanning tool which has the capability to discover, fingerprint, assess and exploit devices across a specified IP range

**Syntax**

nmap <options> <ip range>

- Does not apply if you are using the -iL option.
-By Default NMAP Scans
	- ICMP
	- TCP Syn 443
	- TCP ACK 80
	- First 1000 Ports

**Options**
Scan Types:
- sS: SYN Scans
 	- Default when no options defined
 	- Initiates TCP connection with a target but never complete 3 way handshake
 	- Scans caught by simple firewalls
- sT: TCP Connect Scan
	- Completes 3 way handshake
	- More Noticable
- sU: UDP Scan
	- Really Fast, expect to have reply from closed ports
	- If not response port could be open or filtered
	- Port Knocking and Firewalls
- Full: (TCP Connect) - Noisy but reliable
- Half: open (Stealth or SYN Scan) 
- XMAS: Does not work on Windows
- FIN
- NULL
- ACK

Timing Options:
- T0-T5 
	- Low Number is slower but more quiet
	- T0 request every 5 minutes | T5 Request in parallel every 250ms

Port Options:
- p <port ranges>
	- ranges specified by hyphens
	- When scanning a combination of protocols
		- T: TCP
		- U: UDP
		- S: SCTP

**Common Errors**

**Examples**

nmap -iL IPList -T5
* Scans a given IP List from the file specified at a speed of 250ms delays between requests sent.

### fping

**Usage**

Similar to ping but has the ability to send ICMP messages to multiple targets in one command

**Syntax**

fping <options> <specified IP range>

**Options**
- q: quiet mode
	- Only return results and hide errors
- a: alive mode
	- Show alive boxes
- g: 
	- Used when specifying multiple targets as a net range

**Common Errors**

**Examples**

fping -qag 192.168.10.0/24
*  Sends out a ping sweep to the 254 machines in the 192.168.10.x net range and only returns the live boxes

# Vulnerability Scanning
### NSE (Nmap Scripting Engine)
**Usage**

The nmap scripting engine is used to extend the traditional functionality of nmap to act as more then just a scanning tool. This c based scripting language has 1000's of built in scripts made by the community included by default within the nmap binaries. There are multiple categories all meant for specific goals including discovery, fuzzing, authentication, vulnerability detection, and exploitation.

**Syntax**

nmap <options> --script <script category>

**Script Category Options**

- discovery : Used to discovery new devices across the network range specified in the command.

- version : Used to extend the current functionality of the (-sV) version detection option. Will run all -sV scans and more.
 	- Must use the -sV option to properly function 

- vuln (vulnerability): Used to check if there are any known vulnerabilities present on the range specified reporting what
the vulnerability does along with the cve number associated with it.

**Common Errors**

**Examples**

nmap -iL IPList -sV --script version

The command above will run nse version detection scripts across the network specified in IPList.

### OpenVAS (Open Vulnerability Assessment System)
**Usage**

OpenVAS is a open source vulnerability assessment tool used to automate vulnerability discovery. This tool will test a specified IP range for open ports and services, running multiple scans to discovery, identify and report on any weakness' that may pose a risk to the target. Some vulnerabilities may include denial of service, remote command execution, SQL injection, and more.

Due to being a GUI tool, it is straight forward in usage and options. For a fast scan just enter an IP or range on the homepage and go, for more advanced details hit the purple button for more configuration options

PROS: 
- Lightweight Compared to Nessus
CON : 
- Less Options then Nessus
- Outdated comparatively
- Slows Down Randomly during scans with inconsistent progress bars. 

### Nessus
**Usage**

Nessus is a vulnerability assessment tool that is based off of an old branch of OpenVAS but has since then grown into a competitive enterprise tool. While we are using the free version, it still allows for multiple types of vulnerability scans such as Black box, w/ creds, and passive scanning.

PROS: 
- Many options and configurations to choose from for custom scans
- Ability to save custom scan configurations
- More up to date CVE list
- Easy to set up authentication
CON : 
- Very long initial install
- More Resource intensive then OpenVAS