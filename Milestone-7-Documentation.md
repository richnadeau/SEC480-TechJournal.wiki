# Milestone 7 - Blue Network and vyos Provisioning with Ansible

All PowerShell script additions can be found [here.](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/480-utils.ps1) 

Default JSON found [here.](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/480-utils.json)

## Adding Network switch and port group

The function createNetwork in my 480-utils.ps1 is what is used to create a new network switch and port group. Parameters for this function are -esxi_host_name -vcenter_server and -networkName with only -networkName being required for the script to work. If nothing is inputted for -esxi_host_name and/or -vcenter_server then it will use the defaults in my JSON file for those values instead. Below is the working command.

`createNetwork -networkName BLUE8-WAN -esxi_host_name super8.cyber.local -vcenter_server vcenter.nadeau.local`

## Creating clone of fw-8

Using the script, you should be able to create a based and linked clone using the cloner function. Just remember after making the base clone of your firewall to take a snapshot of your clone before starting it up in the next step. The command below should work if using your 480-utils.

**BIG NOTE FOR THIS:** In order for this to work after cloning the base, you need to make sure that your base snapshot for vyps has all three things checked off. eth0 (or which every interface you decide will be on 480-WAN) needs to be set to get DHCP address, SSH must be enabled, and you MUST delete all hw-id (mac addresses) from your interfaces before snapshotting you base snapshot. This is because VSphere will give your clone new mac addresses when it gets cloned causing interface based configurations (DHCP) to disappear as you are given new interfaces. 

`cloner -config_path ./480-utils.json`

## Starting up a VM

The function startVMs in my 480-utils.ps1 script is what is used to start VMs in my vsphere environment. Parameters for this fuction are -Name -vcenter_server and -Force with only the -Name parameter being required. By default it will use my vcenter server as stated in the JSON file and it will not be forced so it will ask for confirmation before starting the VM. Below is a working command for this function.

`startVMs -Name blue8-fw -vcenter_server vcenter.nadeau.local -Force $true`

## Setting Network Adapter(s) for a VM

The function setNetwork allows us to set all network adapters on a target VM to different virtual networks. Parameters include -vmName, -networkName, and -vcenter_server with only -vmName and -networkName being required. By default it will use vcenter server as stated in JSON file. Below is a working command for the function.

`setNetwork -vmName blue8-fw -networkName "BLUE8-WAN" -vcenter_server vcenter.nadeau.local`

## Getting the First IP address from a VM

The function getIP allows us to retrieve the first IP address a VM is using. This is helpful for getting the IP of the firewall we just cloned as it will be getting a DHCP address. The parameters for this function are -vmName and -vcenter_server with only -vmName being needed. Here is an example of running the function on the script.

`getIP -vmName blue8-fw -vcenter_server vcenter.nadeau.local`

## Installing Ansible

To install Ansible run this command on your xUbuntu box:

`sudo apt install ansible sshpass python3-paramiko`

Then make directories in your 480-utils directory for ansible:

`mkdir ansible`

`cd ansible`

`mkdir blue8-fw`

Create this [ansible.cfg](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/ansible.cfg) in the ansible directory and this [vyos8.txt](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/inventories/vyos8.txt) in the blue8-fw directory. Now you should be able to ping host using this ansible command in ansible directory:

`ansible vyos -m ping -i blue8-fw/vyos.txt --user vyos --ask-pass`

## Configuring you vyos VM using Ansible

Make a config file similar to this ([config.boot.j2](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/files/vyos/config.boot.j2)) with your own encrypted password in it and make a playbook file like [https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/vyos-config.yml](vyos-config.yml) then run this following command in the ansible directory:

`ansible-playbook -i inventories/vyos8.txt --user vyos --ask-pass vyos-config.yml`

Your newly cloned firewall should be correctly configured and good to go now!