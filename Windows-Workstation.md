# Workstation 1
## Routing
* On the windows workstation go to Network and Internet settings
* From here select Change adapter options
* Select the proper adapter that will be used then right-click and select properties
* Select the IPv4 properties and enter in the following information
* IP address: 172.16.1.100, Subnet Mask: 255.255.255.0, Default gateway: 172.16.1.2, DNS Preferred: 172.16.1.12, DNS Alternate: 172.16.1.13

![Routing](https://github.com/TannerWeinacker/Group3final/blob/cae51b7d2d2aa9e1d71eaff2e16e433489c66c99/WindowsRouting.PNG)
## System Configuration
* Change the hostname of this System with either powershell or system settings
### Using powershell
* As administrator run Rename-Computer -NewName "new name here"
### Using Settings
* Go into settings > system > about > Rename this PC 
