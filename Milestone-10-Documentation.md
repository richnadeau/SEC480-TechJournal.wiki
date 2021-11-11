# Milestone 10 - Configuring BLUE.LOCAL via Automation

Sysprep a Server 2019 CORE. Refer back to when we did it [here](https://github.com/richnadeau/SEC480-TechJournal/wiki/Milestone-2-Documentation). Only differences are there is no audit mode (ctrl+shift+f3) so just change admin password. There is also no Disk Cleanup App.

After sysprepping the server and taking a base snapshot. clone it and put it on the BLUE8-WAN network. We will then want to pull the Mac address from it and at a reservation for it on BLUE8-FW's DHCP using ansible. I updated the GetIP function in my [480-utils.ps1](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/480-utils.ps1) PowerShell script to grab the mac address as well as IP if there is one and created a new vyOS playbook.

