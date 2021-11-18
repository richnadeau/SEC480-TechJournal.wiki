# Milestone 11 - Domain Provisioning

### Creating and Setting up FS-BLUE8

Using our 480-utils script, create a new linked clone of our server core base vm that we made last week. After creating a linked clone, make sure to grab its mac address for the next step. After this, go through the same process of using ansible to create a reserved DHCP address via vyOS by using the Ansible Playbook we created last week (vyos-utils.yml)