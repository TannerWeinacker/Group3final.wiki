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
do not use DHCP, 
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
## Setup Wizard