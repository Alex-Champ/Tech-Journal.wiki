## Prompt
As you have probably realized by now, Availability and Redundancy it difficult to achieve and can be highly complex.  In working on these issues and faced with a looming deadline, we often make mistakes of omission or quite simply we don't have the time to architect the perfect system.

Candidly examine your architecture and discuss at least 3 such problem areas. For each of these areas:

1. Identify the problem

2. Propose a solution or technical control that can address the problem. 


## Problem 1: WordPress: Dyanmic Web Content Won't Load and Therefore Doesn't work
### Problem
Web Content from WordPress was not properly loading from a box using a web browser on the WAN network because the dynamic content could not load as it was trying to gather Web Content from a LAN IP address which was hidden behind Vyos and HAProxy.

### Solution
While this was investigated for a potential solution with HAProxy, it was determined that there was no viable solution without an overhaul of the entire infrastructure as the dynamic content was hard-coded with the IP addressing of web01 and web02 on the LAN network. A CDN on WAN could be used to allow the web content to be accessible from the outside while keeping the important data behind the HAProxy load-balancer.

## Problem 2: Firewalls were disabled for the efficiency of configuring services
### Problem
While Redundancy and High Availability was made a priority, given the small period of time we had for each project, there was a compromise on the security front that would never be done in production, firewalls were disabled across web servers and databases for simpler connections, there was no zoning policies across the Vyos routers and minimal rules were set in place for incoming remote connections like SSH.

### Solution
Given a bit more time, the issues faced above could easily be addressed, vyos could have zoning policies and firewall rules implemented, firewall-cmd and ufw could be re-enabled and configured and rules across all boxes for services could be implemented (ex: SSH could be configured under /etc/ssh/sshd_config to not PermitRootLogin)

## Problem 3: LAN and OPT networks should be merged 
### Problem
Web Content was not properly loading from WAN within Wordpress because the dynamic content could not load as it was trying to connect to the LAN IP addresses from WAN.

### Solution
While this was investigated for a potential solution with HAProxy, it was determined that there was no viable solution without an overhaul of the entire infrastructure as the dynamic content was hard-coded with the IP addressing of web01 and web02 on the LAN network.

