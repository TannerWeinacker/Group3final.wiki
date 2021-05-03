## Routing
#### To assign interfaces 
* Use input option 1
* Do not configure VLANs now
The WAN interface name should be changed to em0
The LAN interface name should be changed to em1
If prompted for an optional interface, just select "ENTER"
## Set Interface IP address
Select Option 2 
### If you are setting up WAN
Do not use DHCP, 
enter 10.0.17.12
we are using a 24 bit subnet mask
our Upstream gateway is 10.0.17.2
we are not using IPv6
### If you are setting up LAN
Do not use DHCP, 
the IP address is 172.16.1.2
we are using 24 bit subnet mask
there is not an upstream LAN gateway
no to any DHCP or HTTP 

![Firewall](https://github.com/TannerWeinacker/Group3final/blob/c47fda2a37428f739afc2c0770144d1b34bebd75/firewall.PNG)
## Setup Wizard
* To get to the setup wizard, go to a machine that is configured on the network with a web browser
* Enter in the IP address for the firewall as follows: https://IPADDRESSHERE
* Once in the default username and password will be admin, pfsense
* From there start the setup wizard
* Hostname: fw1-group3
* Domain: group3.local
* Primary DNS: 8.8.8.8
* System Wizard:  Configure WAN Interface to the same IP and Upstream gateway you assigned before.
* RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
* System / User Manager:  Set Root Password
* After making sure the information is correct, everything else should be left to default.