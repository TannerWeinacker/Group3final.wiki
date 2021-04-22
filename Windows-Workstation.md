# Workstation 1
## Routing
* On the windows workstation go to Network and Internet settings
* From here select Change adapter options
* Select the proper adapter that will be used then right-click and select properties
* Select the IPv4 properties and enter in the following information
* IP address: 172.16.1.100, Subnet Mask: 255.255.255.0, Default gateway: 172.16.1.2, DNS Preferred: 172.16.1.12, DNS Alternate: 172.16.1.13
## System Configuration
* Change the hostname of this System with either powershell or system settings
### Using powershell
* As administrator run Rename-Computer -NewName "new name here"
### Using Settings
* Go into settings > system > about > Rename this PC 
# Workstation 2
## Routing
* On the windows workstation go to Network and Internet settings
* From here select Change adapter options
* Select the proper adapter that will be used then right-click and select properties
* Select the IPv4 properties and enter in the following information
* IP address: 172.16.1.101, Subnet Mask: 255.255.255.0, Default gateway: 172.16.1.2, DNS Preferred: 172.16.1.12, DNS Alternate: 172.16.1.13
## System Configuration
* Change the hostname of this System with either powershell or system settings
### Using powershell
* As administrator run Rename-Computer -NewName "new name here"
### Using Settings
* Go into settings > system > about > Rename this PC 
# If DHCP is setup 
* If the DHCP servers are fully functional you can select "Obtain automatically" when setting up the IP address, Subnet Mask, and Default Gateway