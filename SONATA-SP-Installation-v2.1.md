<p align="center"><img src="https://github.com/sonata-nfv/son-install/blob/master/wikiresources/sonata_logo_400px.png" /></p>

***

# Intro
TBD

# Quick installation summary
If your system meets the prerequisites, proceed with running the following commands.

* On a clean Ubuntu 16.04 installation
```
sudo apt-get install -y software-properties-common
sudo apt-add-repository -y ppa:ansible/ansible
sudo apt-get update
sudo apt-get install -y ansible
sudo apt-get install -y git
git clone https://github.com/sonata-nfv/son-install.git
cd son-install
echo sonata | tee /home/ubuntu/.ssh/.vault_pass
ansible-playbook utils/deploy/sp.yml -e "target=localhost plat=sp public_ip=<your_ip4_address> plat_hostname=<your_ip4_address> fqdn=<your_ip4_address> sp_ver=2.1" -v
```

# Prerequisites
## Service Platform
### Hardware:
* Minimal size requirements
    * Memory 4GB RAM
    * CPU 1vCPU
    * Disk 25GB

* Recommended size requirements
    * Memory 8GB
    * CPU 4vCPU
    * Disk 80GB

### Software:
* Ansible 2.3.0+
* Git
* Docker CE 17.06

## NFVI PoP
* Openstack Mitaka (single node installation - multi node is not supported in v2.1) + [SONATA SFC component for VIM](https://github.com/sonata-nfv/son-sp-infrabstract/blob/master/vim-adaptor/utils/README.md)

# Installation Options
## Default Installation
To install SONATA Service Platform v2.1 you only need to follow the steps described above taking into account that the configuration will be the following:

* Ansible target: -> Localhost
* The public IP is the IP in the ipv4 interface card. It is used to access the GUI, BSS and the Gatekeeper

## Custom Installation
For custom installation, a configuration file is available in the folder: `roles/sp/defaults/main.yml`

```
---
# defaults file for sp

nbofvms: 1
pop: alabs
proj: demo
distro: xenial
target: localhost
plat: sp

# The vm_user is used to install and manage the Service Platform
vm_user: "{ ansible_ssh_user }"

# By default public IP is the VM IP address
# Can be changed by the external IP address to access the VM
# DEFAULT: "{{ ansible_default_ipv4.address }}"
public_ip: "{{ ansible_default_ipv4.address }}"

# Hostname
plat_hostname: sonata-sp

# Docker network internal segment name
docker_network_name: son-sp

# SONATA 5G NFV SP development/latest version
sp_ver: 2.1
domain_name: "{{ ansible_default_ipv4.address }}"
fqdn: "{{ domain_name }}"

sp_user: sonata
sp_pass: "$1$SRc2ws2Z$rSdCC/UKiatagNdfsTVuf0"

# Postgres Gatekeeper Password:
gtk_db_pass: "sonata"
gtk_db_user: "sonata"
gtk_db_name: "gatekeeper"

# Postgres Monitoring Password:
mon_db_pass: "sonata"
mon_db_user: "monitoringuser"
mon_db_name: "monitoring"

# Keycloak credentials
gtk_keycloak_pass: "admin"
gtk_keycloak_user: "admin"
```

# Next Steps
Once the service platform is installed. The following steps can be performed to deploy a dummy network service:
* Login to Sonata Service Platform GUI
* Add a new VIM/WIM
* Package on-onboarding
* Login to Sonata Service Platform BSS
* Instance a demo network service from BSS
* Monitoring a function


