## Routing
* Using sconfig use option 8 to set up the network with the information that follows
* IP address: 192.16.1.13, Subnet mask: 255.255.255.0, Default gateway: 172.16.1.2, DNS Preferred: 127.0.0.1, DNS Alternate: 172.16.1.14
## System Configuration
* After configuring the network settings for this machine, select option 1 and add this PC to the domain group3.local
* When prompted to change the hostname of this PC select yes and change the hostname to dc1-group3
## On mgmt1-group3 machine
* Now that we are back on our management machine, we will want to add dc1 to our DNS records and also add it as a server
### Adding new DNS record
* In the forward lookup zone created earlier, right-click and select New Host(A or AAAA)
* Enter the hostname of the machine and the IP address
* Select Add host and the system should now be in the DNS records
### Adding server to mgmt1-group3
* Select manage > Add Servers
* Search for the hostname of the machine and import it into the server
## Adding roles and features
* Since this is going to be used as a redundant Active Directory Domain Services(ADDS) and DNS server we will want to add both ADDS and DNS services to the specific machines
* After these roles are installed on the specific machines, we will want to configure them properly.
* When promoting the servers to Domain Controller, add them to the already created forest group3.local
* From here they should be configured to get all of the data from the already configured DNS server 
