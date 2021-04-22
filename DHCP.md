## System Configuration
### Routing
* Using nmtui set the IP address, Subnet Mask, Default gateway, DNS Servers, and Hostname
* IP address: 172.16.1.10/24
* Default gateway: 172.16.1.2
* DNS Servers: Preferred: 172.16.1.12 Alternate: 172.16.1.13
## Installing DHCP Service
* yum install dhcp
## Configuring DHCP Service
* vi /etc/dhcp/dhcpd.conf

* systemctl start dhcpd
* systemctl enable dhcpd.service
