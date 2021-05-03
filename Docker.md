## Routing
* You will need to go to /etc/netplan
* Edit 00-installer-config.yaml

![Routing Config](https://github.com/TannerWeinacker/Group3final/blob/9cfe32dee163f3c9234e9365301a76ff02ea6c7d/dockerrouting.PNG)
## Docker Installation
### Prerequisites
* Sudo apt install apt-transport-https ca-certificates curl software-properties-common
* curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
* Sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
* Next Update the database with the packages downloaded earlier 
* Sudo apt update
* Let's check to make sure we are downloading from the Docker repo instead of the Ubuntu repo
* apt-cache policy docker-ce
* Once you verified that you are installing from the correct location lets install docker
### Installing Docker
* sudo apt install docker-ce
* After docker is installed let's make sure by using systemctl status docker
## Docker Compose
* sudo curl -L "https://github.com/docker/compose/releases/download/(Version)/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
* sudo chmod +x /usr/local/bin/docker-compose
* Now lets check to see the version is the one we want
* docker-compose --version

