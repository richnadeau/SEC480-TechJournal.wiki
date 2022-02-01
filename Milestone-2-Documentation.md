# Milestone 2 - Sysprep & ADDS
## Creating Server VM

Upload the ISOs to your datastore via rackstation and then you can create the VM on your ESXi. When creating new VM, Name it server19-gui, esxi 6.5, Guest OS family Windows, Microsoft Windows Server 2016 or later (64-bit)>Datastore2>2 CPUs, 4 GB of RAM, 40 GB Thin provisioned space, set it to VM Network for updates on the set up (we will switch this to WAN soon),  CD/DVD Drive Data ISO File pointing at Windows server datastore, add another HDD (40 GB thin provisioned)>Check summary then finish.

## Sysprepping the Server

After the VM is created boot it up and wait for set up (may take a while). Go through the defaults until you get to selecting the operating system that we want. We will want the Server 2019 (Desktop Experience) for the GUI. Then go through the defaults until you get to built in Admin password part.

When at the admin password screen, hit ctrl+shift+f3 to get to sysprep mode. You can select yes to be discoverable by the network if that pops up but you should be looking at a window that looks like this if done successfully.

![](https://raw.githubusercontent.com/richnadeau/SEC480-TechJournal/main/Screenshots/SYSPREP/SYSPREPSS1.png)

Move this window to the side for now and open a PS Admin box. In PS Admin run `sconfig` and we will set up some things here. Hit 5 to change Window Updates to Manual Only then Hit 6 to download and install update until there is no more. (This may take a while and require multiple reboots and update checks) Also make sure Remote management is enabled as well as the time is set to Eastern Time.

When all the updates are finally installed and you get a message saying something along the lines of "no more applicable updates" when you check, you will the want to install VMWare tools to the server. Go to back to your vSphere ESXi environment and right click on the server VM>Guest OS> Install VMWare tools. You will then be able to install VMware tools on the server with the mounted installer via file explorer. (In the drive run the 64installers then do a complete install of it.

After it is installed, do not restart yet to finish configuration. Create deployer admin account using lusrmgr.msc (make sure to remember password and make sure it never expires!) To make sure you have done this correctly type in the following command and make sure you get the following response:

![](https://raw.githubusercontent.com/richnadeau/SEC480-TechJournal/main/Screenshots/SYSPREP/SYSPREPSS2.png)

Next we will want to install an SSH Server on the server by running the following commands as admin PS.

`Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`

`Start-Service sshd`

`Set-Service -Name sshd -StartupType Automatic`

`Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`

`New-ItemProperty -Path HKLM:\Software\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`

After this, we will run a disk clean up using the Windows disk clean up app and checking everything off, go to more options to check and see if there is any shadow copies which there shouldn't be and then click ok. After this finished, we will finally move onto sysprepping the server.

WE will now want to pull a raw unattend file from Devin's repository by running this wget command:

`wget http://raw.githubusercontent.com/gmcyber/480share/master/unattend.xml -OutFile C:\unattend.xml`

We will now sysprep our system using command line rather than the GUI, so you can close the GUI sysprep window. Put this in command line now (If it fails just reboot your system):

`C:\Windows\System32\Sysprep.exe /oobe /generalize /unattend:C:\unattend.xml`

After your server syspreps itself, it will power off. When powered off, we will disconnect the datastore iso and make sure host device is not connected at power on. When this is done, take a base snapshot of the Windows Server VM.

## Setting up the Network

Before we can start installing/configuring ADDS, DNS, and DHCP on our server via SSH PS, we need to edit the network settings. Edit our AD/DC's network settings so that 10.0.17.4 is the static IP, 255.255.255.0 is the subnet mask, and 10.0.17.2 is the gateway and DNS. Also edit the hostname to DCx before continuing onwards. Then restart the server and we can being Installing and configuring the server via SSH PS on our xubuntu machine.

## Installing & Configuring ADDS/DNS/DHCP Through SSH & PowerShell

After the hostname and IP is set for DCx, you can ssh into it using your xubuntu box via terminal:

`ssh deployer@10.0.17.4`

When remoted in it should look something like this

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/ADDS/ADDSSS1.PNG?raw=true)

Now we will want to install ADDS, insert this command in our SSH PowerShell session to get there

`Add-WindowsFeature AD-Domain-Services -IncludeManagementTools`

Now we will want to create a new AD Forest, Install DNS, and Promote server to Domain Controller. Follow these commands and NOTE that you will want to have your hostname changed before this point:

`Install-ADDSForest -DomainName nadeau.local -InstallDns`

You will then be prompted to insert SafeAdmin Password, and then hit "A" on the next prompt to continue the operation of configuring the target server to be the DC, installing DNS, and rebooting it. After the reboot, SSH back into the Windows Server and Install DHCP Service using this command:

`Add-WindowsFeature DHCP -IncludeManagementTools`

To check if Features were installed ok use `Get-WindowsFeature` to see if the correct features are "X'd" off

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/ADDS/ADDSSS2.PNG?raw=true)

## Configuring DNS/DHCP

Let's add a reverse look up zone for our WAN network and then add a DNS A Record with PTR for VCenter.rich.local by putting in the following commands in our SSH Powershell session:

`Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ReplicationScope "Domain"`

`Add-DNSServerResourceRecordA -CreatePtr -Name Vcenter -IPv4Address 10.0.17.3 -ZoneName nadeau.local`

After running these commands your DNS should look something like this:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/DNSDHCP/DNSDHCPSS1.PNG?raw=true)

Moving onto DHCP, this is how you will want to configure it on SSH PowerShell session:

`Add-DhcpServerInDC -DnsName DC8.nadeau.local -IPAddress 10.0.17.4`

NOTE: If you are having trouble with the above command make sure the account you are using is an Enterprise Admin.

`Add-DhcpServerV4Scope -Name "DHCP Scope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0`

`Set-DhcpServerV4OptionValue -DnsServer 10.0.17.4 -Router 10.0.17.2`

`Set-DhcpServerv4Scope -ScopeId 10.0.17.4 -LeaseDuration 1.00:00:00`

`Restart-service DHCPserver`

After this is done your DHCP Scope should look something like this:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/DNSDHCP/DNSDHCPSS2.PNG?raw=true)

Now is a good time to put your xubuntu-wan machine on DHCP.

## Enabling Remote Desktop

To enable Remote Desktop on your DC, run this following command:

`Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0`

`Enable-NetworkFirewallRule -DisplayGroup "Remote Desktop"`

Next we will want to install Remmina on our xubuntu in order to test that our remote desktop connection works. On the xubuntu WAN machine run these commands to install Remmina:

`sudo apt-add-repository ppa:remmina-ppa-team/remmina-next`

`sudo apt update`

`sudo apt install remmina remmina-plugin-rdp remmina-plugin-secret`

After this you will be able to set up and use the Remmina application to remote desktop into your Domain Controller.

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/RDP/RDPSS.PNG?raw=true)

## Creating my named Domain Admin User

Again, through Powershell, we will be creating my Domain Admin account to use for future Milestones. Follow these following commands on SSH Powershell session:

`New-ADUser -Name rich.nadeau-adm -DisplayName 'Richie Nadeau Admin' -ChangePasswordAtLogon $false`

`Set-ADAccountPassword rich.nadeau-adm`

NOTE: For this make sure the first prompt you put in is blank as there is no password on the account yet.

`ADD-ADGroupMember -Identity 'Domain Admins' -Members rich.nadeau-adm`

NOTE: Do the same command for adding deployer to 'Enterprise Admins'

`Enable-ADAccount rich.nadeau-adm`

This what your created domain admin account should look like after it is created:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/DNSDHCP/DNSDHCPSS3.PNG?raw=true)