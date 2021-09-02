First we want to log in to our SuperMicro server and mount the VMWare Installer onto the server. 
After navigating to the SuperMicro server (http://super-impiX.cyber.local) and inserting given operater creds, you must go to Virtual Media>CD-ROM Image.
For the image use these:
Share Host:  Rackstation
Path to Image: \isos\F21\VMware-VMvisor-Installer-201912001-15160138.x86_64.iso
User: user.name@cyber.local
Password: Password Here

After this, we must shut down the server by going to system and clicking power off. Then we go to remote control>iKVM/HTML5 and click the iKVM/HTML5 button to launch the console. Then power back on the server by going back to system and hitting power on. You will start to see things popping up in the console and will hit F11 on the second screen to choose what you want to boot up to. When you get there choose the "UEFI: ATEN Virtual CDROM YSOJ" and hit enter