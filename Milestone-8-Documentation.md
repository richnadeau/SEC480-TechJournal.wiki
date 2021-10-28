# Milestone 8 - Deploying and Post Provisioning of BlueX Linux Servers

## Configuring DHCP on BLUE8-FW Through Ansible

First we need to create a static rout for our 480-WAN network to route to our BLUE8 network. Here are the following vyOS commands to do so on our 480-fw:

`set protocols static route 10.0.5.0/24 next-hop 10.0.17.200`

`commit`

`save`

The network for this static route is the BLUE8 network and the next-hop IP is the blue firewall 480-WAN interface IP.

Here is the [inventory](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/inventories/vyos8-2.yaml) and [playbook](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/vyos-blue.yml) I used to make it happen.

## Ansible Automation on CentOS

First, you will want to make 3 linked clones from the centos7 base image that we have. We can do this using our script from before. Once they are cloned, started up, and we get their IP addresses from the script, we can begin to create their Ansible script.