# Milestone 7 - Blue Network and vyos Provisioning with Ansible

All PowerShell script additions can be found [here.](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/480-utils.ps1) 

Default JSON found [here.](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/480-utils.json)

## Adding Network switch and port group

The function createNetwork in my 480-utils.ps1 is what is used to create a new network switch and port group. Parameters for this function are -esxi_host_name -vcenter_server and -networkName with only -networkName being required for the script to work. If nothing is inputted for -esxi_host_name and/or -vcenter_server then it will use the defaults in my JSON file for those values instead. Below is the working command.

`createNetwork -networkName BLUE8-WAN -esxi_host_name super8.cyber.local -vcenter_server vcenter.nadeau.local`

## Creating clone of fw-8

Using the script, you should be able to create a based and linked clone using the cloner function. Just remember after making the base clone of your firewall to take a snapshot of your clone before starting it up in the next step. The command below should work if using your 480-utils.

`cloner -config_path ./480-utils.json`

## Starting up a VM
