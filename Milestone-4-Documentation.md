# Milestone 4 - VCenter AD Integration, PowerCLI and Linked Clones

## Active Directory as an SSO Provider

We will now be adding your domain, nadeau.local in my case, as a SSO Provider. Log in as administrator@vsphere.local on VCenter. When logged in, drop down menu then click on administration to go to the administration page. Scroll down to "Single Sign On" and click "Configuration" underneath it. When on that page click on "Active Directory Domain". Select vcenter.nadeau.local and click "Add Domain".

Domain: yourdomain.local

Organizational Unit: (Leave Empty For Default)

Username: Domain Admin Account

Password: Domain Admin Password

After this is filled out correctly, hit join. We will now need to reboot vcenter to apply these changes. Navigate to https://vcenter.nadeau.local:5480 to get to the VMware Appliance Management page and log in there using Administator@vsphere.local creds (NOTE: You need to use https for this to work). When logged in go to actions on the top right, then reboot. (This will take some time)

When it boots back up and you can connect to the vcenter login page again. Log in as administrator@vsphere.local and go back to administration>SSO>Configuration. Go to identity sources this time and add identity source. It should look like this if everything was done correctly so far.

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/ADSSO/ADSSOSS1.PNG?raw=true)

Make sure to set as default after it is added as well so you don't have to specify domain every time you login. Next we will go to administration>SSO>Users and Groups. Next, select Groups, scroll down till you see the administrators group and click on it, then click add members. On this page, next to add members make sure to select your domain in the drop down menu before searching for your domain admin group to add. It should look like this before you hit save:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/ADSSO/ADSSOSS2.PNG?raw=true)

Test to make sure your domain admin account can login and has permissions. When logged in, your screen should be able to look like this:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/ADSSO/ADSSOSS3.PNG?raw=true)

## Licensing vCenter and superx

To assign a license to our vCenter, we will go to out vCenter, login as domain admin, right-click vcenter.nadeau.local, and assign license. Right now it is selected on evaluation license, but we will want to go to new license, put in our vCenter license key (not to be confused with out vSphere license key, we will use that later), then make the license name vcenter-480-f21, then select ok. Go back to assign a license and make sure it looks something like this before continuing:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/LICENSE/LICENSESS1.PNG?raw=true)

Next we will be licensing the our superx esxi. Go to hosts and clusters and drop down until you see superx.cyber.local. Right-click it and hit assign license. Go through the same process and name the license esxi-superx. It should lik this when it's done:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/LICENSE/LICENSESS2.PNG?raw=true)

You can also go to Menu>Administration>Licensing>Licenses to check to make sure your two licenses are now there now. You should no longer get the license warning next time you log into your vCenter.

## CentOS 7 Base Image

First, you will want to upload the CentOS7 ISO to our ISOs directory in our datastore the same way we have with other ISOs. If you get an error when trying to upload CentOS ISO navigate to your superx ESXi, accept the certificate, then repeat the upload, it should work now. After that is done, we will begin to create a Base snapshot for CentOS.

Create New VM on Vcenter where your other VMs are located, Create new VM, next>name it "centos7.2009.base", next>next>put it on datastore2, next>Compatible with 6.5, next>Linux, CentOS7(64-bit), next>1 CPU, 2GB RAM, 16GB thin provisioned HDD, put it on VM Network, add another HDD 30GB thin provisioned, CD ROM datastore ISO CentOS7 ISO connect at power on, next> Check Summary:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/CENTOS/CENTOSSS1.PNG?raw=true)

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/CENTOS/CENTOSSS2.PNG?raw=true)

Then you will power it on. Press Enter to begin installation process after it boots up. When created with CentOS7 Installer GUI, make sure English US keyboard is selected and hit continue, go to installation destination and make sure the OS is installed on the 16 GB drive and hit done, then go to software selection and make sure you select infrastructure server and hit done there. Before beginning installation, make sure your options look something like this:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/CENTOS/CENTOSSS3.PNG?raw=true)

After beginning installation you will want to set root password and create deployer account that shares the same password. Make sure the deployer account is an administrator. When this is finished we will wait for the installation to complete. You will need to reboot in order for installation to complete.

When CentOS is booted, log in as root and go to nmtui to make sure the connection is activated automatically, then run updates.

`nmtui`

`yum update -y`

When it finishes the update clean the cache and start the sysprepping process

`yum clean all`

`sys-unconfig`

This should shut down your CentOS box. Before we grab the snapshot we will want to open up the VM Settings, switch CD drive to Client Device and make sure it doesn't connect at power on, then hit ok. Then we will finally grab a base snapshot of that CentOS VM.

## PowerShell(pwsh) Visual Studio Code and PowerCLI

We will begin to get our softwar development enviornment up and running. We are now going to install a snap on our xubuntu box to distribute powershell. Run this on xubuntu

`sudo snap install powershell --classic`

We will now invoke powershell on our xubuntu box:

`pwsh`

In PowerShell, we will want to install PowerCLI:

`Install-Module VMWare.PowerCLI -Scope CurrentUser`

Hit Y for yes

You should check to make sure your PowerCLI installed correctly:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/PWSH/PWSHSS1.PNG?raw=true)

We will now finish configuring PowerCLI

`Set-PowerCLIConfiguration -InvalidCertificate Action Ignore`

Lets now try to connect to our vCenter through PowerCLI

`Connect-VIServer -Server vcenter.nadeau.local`

Specify your domain admin creds to login, if successful login, it should look something like this:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/PWSH/PWSHSS2.PNG?raw=true)

We will now go back to vCenter and create a new VM and template folder under nadeau.local. Name the folder BASE-VMs and add the CentOS7 base VM we just created onto there.

Back to our PowerCLI terminal that we are logged into our vCenter on, run these following commands:

`$base_vm = Get-VM -Name centos7.2009.base`

`$snapshot = Get-Snapshot -VM $base_vm -Name "Base"`

`$vmhost = Get-VMHost -Name super8.cyber.local`

`$dstore = Get-DataStore datastore2-super8`

`$newvm = New-Vm -Name "fog" -VM $base_vm -LinkedClone -ReferenceSnapShot $snapshot -VMHost $vmhost -Datastore $dstore`

`$newvm`

`$newvm | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName 480-WAN -Confirm:$false`

`$newvm | Start-VM`

All these lines of code creates a cloned VM of the CentOS base we made that we will be using for fog, change the network adapter so that it is on our WAN network, and finally start our VM.