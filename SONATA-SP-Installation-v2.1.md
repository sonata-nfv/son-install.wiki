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
git checkout v2.1
ansible-playbook utils/deploy/sp.yml
```

# Prerequisites


# Installation Options
## Default Installation
## Custom Installation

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
