# Milestone 11 - Domain Provisioning

### Creating and Setting up FS-BLUE8

Using our 480-utils script, create a new linked clone of our server core base vm that we made last week. After creating a linked clone, make sure to grab its mac address for the next step using GetIP. After this, go through the same process of using ansible to create a reserved DHCP address via vyOS by using the Ansible Playbook we created last week (vyos-utils.yml). After this is done, start the VM up and wait for it to come up before running the next script.

We will then set up a static IP for our server by using the script we created last week as well for Windows Networking.

`ansible-playbook -i inventories/windows.yaml --ask-pass windows-networking.yml`

After it reboots, we will then want to join the server to the domain. Let's boot up two Windows 10 Workstations while we are at it so we can join them together. No DHCP reservations will be needed for the workstations. When they are all up and running. Run the [domain joiner playbook](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/domain-joiner.yml).

`ansible-playbook -i inventories/windows.yaml --ask-pass domain-joiner.yml`

Try logging via SSH into BLUE8 account on a workstation and server to test to see if it worked!

Next we will shift our focus to the workstations. This next playbook is used to enable RDP connections for our Domain admin accounts as well as put on High Performance power mode. Run the [windows remote access playbook](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/windows-remote-access.yml).

`ansible-playbook -i inventories/windows.yaml --ask-pass windows-remote-access.yml`

Check to see if you can connect to the Windows Workstation using RDP with domain admin account!

Lastly, we will be installing software using this next playbook. We will install Chrome, Slack, and Putty successfully on the workstations using this [windows software playbook](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/windows-software.yml).

`ansible-playbook -i inventories/windows.yaml --ask-pass windows-software.yml` 
