## System Configuration
### Routing
* Using nmtui set the IP address, Subnet Mask, Default gateway, DNS Servers, and Hostname
* IP address: 172.16.1.10/24
* Default gateway: 172.16.1.2
* DNS Servers: Preferred: 172.16.1.12 Alternate: 172.16.1.13
## Installing DHCP Service
* yum install dhcp
## Configuring DHCP Service
![DHCP](https://github.com/TannerWeinacker/Group3final/blob/11327c0691f6fc48222b1faafb5101e2d5ebe266/dhcp_config.PNG)
* vi /etc/dhcp/dhcpd.conf
* subnet 172.16.1.0 netmask 255.255.255.0 {
* range 172.16.1.100 172.16.1.150;
* option domain-name "group3.local"
* option routers 172.16.1.2
* option broadcast-address 172.16.1.255;
* default-lease-time 600;
* max-lease-time 7200;
* }
## Starting DHCP
* systemctl start dhcpd
* systemctl enable dhcpd.service
