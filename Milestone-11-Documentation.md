# Milestone 11 - Domain Provisioning

### Creating and Setting up FS-BLUE8

Using our 480-utils script, create a new linked clone of our server core base vm that we made last week. After creating a linked clone, make sure to grab its mac address for the next step using GetIP. After this, go through the same process of using ansible to create a reserved DHCP address via vyOS by using the Ansible Playbook we created last week (vyos-utils.yml). After this is done, start the VM up and wait for it to come up before running the next script.

We will then set up a static IP for our server by using the script we created last week as well for Windows Networking.

