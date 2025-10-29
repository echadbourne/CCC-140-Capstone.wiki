# Tools Installation

## Windows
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
* ``sudo apt-get install ca-certificates curl``
* ``curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add - ``
* ``sudo install -m 0755 -d /etc/apt/keyrings``
* ``sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc``
* ``echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null``
* ``sudo apt-get update``
* ``sudo apt-get install docker-ce``
#### Container Installation
* ``git clone https://github.com//emalderson/ThePhish.git``
* ``cd ThePhish/docker``
* ``docker-compose up``
### CAPEV2 (WIP)
* Reference: https://capev2.readthedocs.io/en/latest/installation/index.html

#### Installing KVM:
Download the installation script here: [kvm-qemu.sh](https://github.com/kevoreilly/CAPEv2/blob/master/installer/kvm-qemu.sh#L37)
* Replace the `<WOOT>` Instances with QEMU since this is a laboratory environment and not for production

Make the script executable and run it with the below commands:
```
$ sudo chmod a+x kvm-qemu.sh
$ sudo ./kvm-qemu.sh all <username> | tee kvm-qemu.log
```
Once the script runs, reboot the machine

Install Virtual Machine Manager with the following command:
```
$ sudo ./kvm-qemu.sh virtmanager <username> | tee kvm-qemu-virt-manager.log
```
Reboot again after installation

#### Installaing CAPE
[]

# Sources
* [Kali Docker Installation](https://www.kali.org/docs/containers/installing-docker-on-kali/)
* [Debian Docker Installation](https://docs.docker.com/engine/install/debian/#install-from-a-package)
