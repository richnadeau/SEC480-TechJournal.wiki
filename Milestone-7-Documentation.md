# Milestone 7 - Blue Network and vyos Provisioning with Ansible

All PowerShell script additions can be found [here.](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/480-utils.ps1) 

Default JSON found [here.](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/480-utils.json)

## Adding Network switch and port group

The function createNetwork in my 480-utils.ps1 is what is used to create a new network switch and port group. Parameters for this function are -esxi_host_name -vcenter_server and -networkName with only -networkName being required for the script to work. If nothing is inputted for -esxi_host_name and/or -vcenter_server then it will use the defaults in my JSON file for those values instead. Below is the working command.

`createNetwork -networkName BLUE8-WAN -esxi_host_name super8.cyber.local -vcenter_server vcenter.nadeau.local`

## Creating clone of fw-1