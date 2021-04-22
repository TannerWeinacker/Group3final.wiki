## System Configuration
### Network Setup
* nmtui
* IP address: 172.16.1.199
* Default Gateway: 172.16.1.2
* DNS Servers: Preferred: 172.16.1.12 Alternate: 172.16.1.13
* Domain name:  group3.local
### User accounts 
* useradd group3
* passed group3
* usermod -aG wheel group3
## How to install
* you only need to install once on the controller system
* sudo apt install ansible sshpass python3-paramiko
* To check do ansible --version
# If you want to do this on multiple machines follow below
## Next make a new file in /etc/sudoers.d/
* make a file named final
* In the file enter in "username       ALL=(ALL)     NOPASSWD: ALL"
## Next Generate a ssh key
* ssh-keygen
* then transfer the key over to the other machine by
* ssh-copy-id -i ~/.ssh/mykey user@host
* [SSH-copy](https://www.ssh.com/ssh/copy-id)
## Creating roles/inventory.txt
* Make new directories ansible/roles
* put the hostname of the machines in a txt file in the ansible directory
* This can be a useful tool to test if the connectivity is active between the machines
* To test use  "ansible all -m ping -i inventory.txt"