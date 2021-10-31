# Milestone 8 - Deploying and Post Provisioning of BlueX Linux Servers

## Configuring DHCP on BLUE8-FW Through Ansible

First we need to create a static rout for our 480-WAN network to route to our BLUE8 network. Here are the following vyOS commands to do so on our 480-fw:

`set protocols static route 10.0.5.0/24 next-hop 10.0.17.200`

`commit`

`save`

The network for this static route is the BLUE8 network and the next-hop IP is the blue firewall 480-WAN interface IP.

Here is the [inventory](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/inventories/vyos8-2.yaml) and [playbook](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/vyos-blue.yml) I used to make it happen. This is the command used to run the playbook.

`ansible-playbook -i inventories/vyos8-2.yaml --ask-pass vyos-blue.yml`

## Ansible Automation on CentOS

First, you will want to make 3 linked clones from the centos7 base image that we have. We can do this using our script from before. Once they are cloned, started up, and we get their IP addresses from the 480-utils script using the getIP function, then we can begin to create their Ansible script. 

Here is the [inventory](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/inventories/linux.yaml) and [playbook](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/centos-playbook.yml) I used to make it happen. Make sure to add your generated SSH public key for your environment or else you will not be able to SSH into your boxes with the key as it is pass phrase protected AND you need the private key which is obv. not posted (Use `ssh-keygen` to generate keys). This is the command used to run the playbook.

`ansible-playbook -i inventories/linux.yaml --ask-pass centos-playbook.yml -K`

## Ansible Automation on Ubuntu