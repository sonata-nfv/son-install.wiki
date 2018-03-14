<p align="center"><img src="https://github.com/sonata-nfv/son-install/wiki/images/sonata_logo_400px.png" /></p>

***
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
git branch v3.1
echo sonata | tee ~/.ssh/.vault_pass
ansible-playbook utils/deploy/sp.yml -e "target=localhost public_ip=<your_ip4_address>" -v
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
* Openstack Mitaka (single node installation - multi node is not supported in v3.1 when SFC is used) + [SONATA SFC component for VIM](https://github.com/sonata-nfv/son-sp-infrabstract/blob/master/vim-adaptor/utils/README.md)

# Installation Options
## Default Installation
To install SONATA Service Platform v3.1 you only need to follow the steps described above taking into account that the configuration will be the following:

* Ansible target: -> Localhost
* The public IP is the IP in the ipv4 interface card. It is used to access the GUI, BSS and the Gatekeeper API

## Custom Installation
For custom installation, a configuration file is available in the folder: `group_vars/sp/vault.yml`
This file is encrypted. To open it, the password should be located `~/.ssh/.vault_pass`. The default password is `sonata`.
To edit the encrypted file you can use the following command: `ansible-vault edit group_vars/sp/vault.yml`
```
# VARs for MONITOR pgSQL database
upassword: sonata
urootpw: 1234
dbname: monitoring
dbuser: monitoringuser

# VARs for GATEKEEPER pgSQL database
gtk_db_name: gatekeeper
gtk_db_user: sonatatest
gtk_db_pass: sonata

# VARs for GATEKEEPER USER MGMT
gtk_keycloak_user: admin
gtk_keycloak_pass: admin

# VARs for IA
ia_repo_user: sonatatest
ia_repo_pass: sonata

#VARs for Monitoring
mon_db_name: monitoring
mon_db_user: monitoringuser
mon_db_pass: sonata
```

To change the default configuration of installation, the following file can be edited: `roles/sp/defaults/main.yml`

```
---
######################
# defaults file for sp
######################

nbofvms: 1
pop: alabs
proj: demo
distro: xenial
plat: sp

########################
# Docker network segment
########################
# Docker network name
docker_network_name: son-sp

#############################################
# SONATA 5G NFV SP specific version variables
#############################################
# SONATA SP Version. This installer was created to deploy version 3.1
sp_ver: 3.1

# SONATA SP Hostname. Default Public IP address
plat_hostname: "{{ public_ip }}"

# SONATA SP Domain Name. Default Public IP address
domain_name: "{{ public_ip }}"

# SONATA SP fqdn. Default Public IP address
fqdn: "{{ public_ip }}"

# SONATA SP User created by son-install
sp_user: sonata
sp_pass: "$1$SRc2ws2Z$rSdCC/UKiatagNdfsTVuf0"

```

# Next Steps
Once the service platform is installed. The following steps can be performed to deploy a dummy network service:
* [Login to Sonata Service Platform GUI ](https://github.com/sonata-nfv/son-gui/wiki/User-login)
* [Add a new WIM/VIM](https://github.com/sonata-nfv/son-gui/wiki/Add-new-WIM-VIM) 
* [Package on boarding](https://github.com/sonata-nfv/son-gkeeper/wiki/Package-on-boarding-feature)
* [Login to Sonata Service Platform BSS](https://github.com/sonata-nfv/son-bss/wiki/Usage-User-Login)
* [Instance a demo network service from BSS](https://github.com/sonata-nfv/son-bss/wiki/Usage-Network-Service-Instantiation)
* Monitoring a function