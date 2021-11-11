# Milestone 10 - Configuring BLUE.LOCAL via Automation (Ansible)

### Sysprep Server Core

Sysprep a Server 2019 CORE. Refer back to when we did it [here](https://github.com/richnadeau/SEC480-TechJournal/wiki/Milestone-2-Documentation). Only differences are there is no audit mode (ctrl+shift+f3) so just change admin password. There is also no Disk Cleanup App.

### vyOS DHCP Reservation

After sysprepping the server and taking a base snapshot. clone it and put it on the BLUE8-WAN network. We will then want to pull the Mac address from it and at a reservation for it on BLUE8-FW's DHCP using ansible. I updated the GetIP function in my [480-utils.ps1](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/480-utils.ps1) PowerShell script to grab the mac address as well as IP if there is one and created a new vyOS [playbook](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/vyos-utils.yml) to reserve an IP for our newly cloned Server Core.

`ansible-playbook -i ./inventories/vyos8-2.yaml --ask-pass ./vyos-utils.yml`

### Configuring Server Core's Network Settings

Next I booted up and configured the networking for the new server core via Ansible. Here is the [inventory](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/inventories/windows.yaml), [playbook](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/windows-networking.yml), and this [dhcp-to-static](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/files/dhcp-to-static.ps1.j2) powershell script (via jinja) to run this.

`ansible-playbook -i ./inventories/windows.yaml --ask-pass ./windows-networking.yml`

### Installing and Configuring Domain Controller on Server Core

Next I installed Domain Services and forest via ansible. Here is the [inventory](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/inventories/windows.yaml), [playbook](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/windows-domain.yml).

`ansible-playbook -i ./inventories/windows.yaml --ask-pass ./windows-domain.yml`

### Adding OUs on Domain Controller

Finally I added OUs to the domain by installing a module that supports adding OUs via Ansible. After that, I was able to add a new OU where I wanted on the domain via prompts. Here is the [inventory](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/inventories/windows.yaml) and here is the [playbook](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/create-ous.yml).

`ansible-playbook -i ./inventories/windows.yaml --ask-pass ./create-ous.yml`