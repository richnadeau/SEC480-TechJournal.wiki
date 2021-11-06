# Complex Linux Service Ansible (Cockpit)

TIP: If recieving this following error shown below while trying to run a playbook, delete the known_hosts files in your .ssh directory.

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/ANSTIP/ANSTIPSS1.PNG?raw=true)


This is the order I ran my playbooks so that they worked:

This [playbook](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/ansible/cockpit-playbook.yml) is for setting up the cockpit dashboard that the other linux machines will be added to when they are set up.

`ansible-playbook -i inventories/cockpit.yaml --ask-pass cockpit-playbook.yml -K`

This is for setting up centos boxes and setting them up with cockpit so they can be added to the dashboard

`ansible-playbook -i inventories/wan-centos.yaml --ask-pass centos-playbook.yml -K`

This is for setting up Ubuntu boxes and setting them up with cockpit so they can be added to the dashboard

`ansible-playbook -i inventories/wan-ubuntu.yaml --ask-pass ubuntu-playbook.yml -K`