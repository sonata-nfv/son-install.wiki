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

# Next Steps
