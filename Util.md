## System Configuration
### Network Setup
* nmtui
* IP address: 172.16.1.15
* Default Gateway: 172.16.1.2
* DNS Servers: Preferred: 172.16.1.12 Alternate: 172.16.1.13
* Domain: group3.local
### User accounts
* useradd group3
* passed group3
* usermod -aG wheel group3
## Setting up ansible
* Make a file named final
* In the file enter in "username       ALL=(ALL)     NOPASSWD: ALL"
* You can also scp this file over if you want to do it that way!