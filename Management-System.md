## Routing
#### On server manager, lets first assign the proper IP address, Subnet mask, and Default Gateway.
* For this lab, we are using 172.16.1.14/24 for our IP address and Subnet mask, our Default gateway will be the IP address of the LAN segemnent for our Firewall. In this case we are using 172.16.1.2.
* For the preferred and alternate DNS Server we will be assigning these to our DC1 and DC2 machines. In this case we are using 172.16.1.12 and 172.16.1.13
## System Configuration
* Change Computer name to mgmt1-group3
## Roles and Features
* Next, select the manage menu and select "Add Roles and Features"
* When prompted for server roles select "Active Directory Domain Services" and "DNS Server"
* When promoting this server to a domain controller add a new forest named "group3.local"
* After reboot go to the DNS manager, go to group3.local and create a "New Host(A or AAAA) enter the hostname for the firewall(fw-group3) at 172.16.1.2
* Select Reverse Lookup Zones and create a new zone. Create it for 172.16.1
