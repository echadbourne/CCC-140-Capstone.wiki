# Tools Installation

## Windows

> These Windows tools are no longer used in the project

### PE Studio Basic (Version 9.61)
* Navigate to https://www.winitor.com/download to download the most recent version of PE Studio basic
* Navigate to the directory where PE Studio is stored and execute the ``pestudio.exe`` file
### Strings (Version 2.54)
* Navigate to https://learn.microsoft.com/en-us/sysinternals/downloads/strings and download the most recent version of Strings.
* Navigate to the directory where the String program is stored, open a command line within that directory, and then run the command ``strings64.exe``
* Accept the Conditions
## Linux
### The Phish (WIP)
#### Docker Installation

Install Docker's GPG key
```
sudo apt-get install ca-certificates curl
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add - 
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
```
Add Docker's repository to the accepted repositories for Apt
```
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
Update Apt and install Docker-Compose
```
sudo apt-get update
sudo apt-get install docker-ce
```
#### Container Installation

Install ThePhish from its Github repository and start the Docker container
```
git clone https://github.com//emalderson/ThePhish.git
cd ThePhish/docker
docker-compose up
```

# Sources
* [Kali Docker Installation](https://www.kali.org/docs/containers/installing-docker-on-kali/)
* [Debian Docker Installation](https://docs.docker.com/engine/install/debian/#install-from-a-package)
