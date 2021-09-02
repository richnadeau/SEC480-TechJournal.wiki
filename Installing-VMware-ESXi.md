First we want to log in to our SuperMicro server and mount the VMWare Installer onto the server. 
After navigating to the SuperMicro server (http://super-impiX.cyber.local) and inserting given operater creds, you must go to Virtual Media>CD-ROM Image.

*SS-1*

For the image use these:

Share Host:  Rackstation

Path to Image: \isos\F21\VMware-VMvisor-Installer-201912001-15160138.x86_64.iso

User: user.name@cyber.local

Password: Password Here

After this, we must shut down the server by going to system and clicking power off. Then we go to remote control>iKVM/HTML5 and click the iKVM/HTML5 button to launch the console. Then power back on the server by going back to system and hitting power on. You will start to see things popping up in the console and will hit F11 on the second screen to choose what you want to boot up to. When you get there choose the "UEFI: ATEN Virtual CDROM YSOJ" and hit enter.

After a bit of loading, you will hit a screen that looks like this

**SS-2**

Hit enter at this page, then F11 at the next page to accept User License Agreement. It will then scan for network drives and pick up two drives. We will want to install on the smaller Micron drive now so select that drive and hit enter. It will then scan the drive to see if there is an ESXi or VMFS found on it. If a VMFS is found on it you can click enter on the message saying it cannot be preserved. If an ESXi is found it will ask if you want to upgrade or Install ESXi, you will want to install it and overwrite VMFS.

On the next screen you will want to select US Default for keyboard layout. Then you will set up the root password for the ESXi (DO NOT forget this password, it is unrecoverable) After that you will be prompted to install the ESXi so click F11 to do so.

After it finishes installing unmount the drive via the supermicro web page as operator and reboot the server. When it finishes booting you will be able to hit F2 and put in your recently made root creds to configure the ESXi. First we will give the server its assigned static IP. To do this we will go into Configure Management Network>IPv4 Configuration. When there you will select Set Static IPv4 Address and insert your assigned ESXi IP and then hit enter. After that you will configure the DNS statically and make your hostname "superx". Double check to make sure DNS suffix is cyber.local before hitting escape and hitting yes to apply changes to network settings.