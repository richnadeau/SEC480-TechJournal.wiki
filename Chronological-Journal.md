**9/2/2021**

-Logged into SuperMicro server and mounted VMWare Installer

-Installed VMWare ESXi but got stuck as I could not log in with my recently made creds

**9/3/2021**

-Was able to do get to my ESXi install and wipe the previous student's install

-Created Datastore

-Created VSwitch

-Created first VM on the ESXi (480-fw8)

**9/6/2021**

-Booted up and Configured Firewall

-Took a snapshot of base Firewall

-Create xubuntu VM

-Ran set up script and snapshotted a base xubuntu

**9/7/2021**

-Put xubuntu on the 480-WAN network

-Created new admin user for xUbuntu and deleted base one

**9/15/2021**

-Sysprepped Windows Server

-Snapshotted Base Windows Server

-Configured IP/Hostname for DC8

**9/16/2021**

-Installed and Configured ADDS via SSH PS on DC8

-Created nadeau.local domain

-Installed and Configured DNS/DHCP via SSH PS on DC8

-Added Named Domain Admin User on nadeau.local

-Enabled Remote Desktop on DC8

-Changed DNS server for xubuntu to point to DC8 and installed Remmina on xubuntu as well.

-Installed and configured vCenter and added my Super8.cyber.local ESXi as a Host

**9/23/2021**

-Configured AD as SSO Provider for vCenter

-Licensed vCenter and ESXi

-Created Base CentOS7 image

-Installed PowerShell + PowerCLI onto xubuntu machine

-Created "fog" VM off of Base CentOS7 Image via PowerCLI

**9/30/21**

-Configured Second Disk on "fog" VM

-Installed FOG on "FOG" VM

-Added DHCP options so PXE boot would work for FOG

-Successfully captured images of base xUbuntu and base CentOS7 using FOG

-Successfully deployed images of base xUbuntu and base CentOS7 using FOG

**10/7/21**

-Installed Visual Studio Code onto my xUbuntu machine

-Cloned/Linked my SEC-480 GitHub repo to VSC

-Installed PowerShell Extension

**10/14/21**

-Begun working on Script for creating Linked/Full Clones from base snapshot

**10/16/21**

-Met with Devin for some help with PowerShell Script

**10/17/21**

-Worked a lot on PowerShell Script and have it to a point where it works besides graceful fails. (No luck with them yet)

**10/18/21**

-Worked on it a bit more with no luck. Need to work on other assignments for Capstone/Other classes so demoing and submitting the mostly working code

**10/21/21**

-Added Functions for Milestone 7 to powershell script

-Installed Ansible on xUbuntu

-Created Playbook, Ansible Config file, and was able to automate the firewall's configuration successfully.

**10/28/21**

-Finished Ansible Playbook for configuring vyOS DHCP

-Started Ansible Script for CentOS config

**10/31/21**

-Finished Ansible Script for CentOS config

-Made baseline snapshot for Ubuntu server 20.04

-Finished Ansible Script for Ubuntu Server config

**11/4/21**

-Started and finished Ansible Playbook for cockpit dashboard server

-Figured out how to fix MitM suspicious error (delete known_hosts)

**11/5/21**

-Edited Ubuntu and Centos Playbooks to deploy cockpit

-Added Centos and Ubuntu boxes to cockpit dashboards

**11/11/21**

-Sysprepped Windows Core Server

-Made Ansible Playbooks for DHCP Reservation, Network Configuration, Domain Install/Config, and OU Creation

-Made Inventory for Windows Core Server

-dc-blue8 created and setup using Ansible Playbooks