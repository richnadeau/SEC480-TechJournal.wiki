# Milestone 5 - FOG

## FOG Installation

Turn your CentOS FOG VM on if it is not on already. It should receive an IP address from DHCP if everything is set up correctly so far. We will want to make our FOG VM have a static ip of 10.0.17.5 and make an A record with associated PTR record of it in our DNS. You can add DNS record by doing what we did before by SSH'ing into the Server. Using `nmtui` you can change the static address and change hostname to "fog" as well. Your nmtui should look something like this to change over:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/FOG/FOGSS1.PNG?raw=true)

You can use nslookup and try to ping other machines on the WAN network to make sure DNS is working fine for the FOG VM now. We will now need to format our second disk in order for images to be stored onto there. Follow these commands/prompts to format your second drive:

`fdisk /dev/sdb`

Command: `n`

Select: `p`

Partition Number: default

First Sector: default

Last Sector: default

Command: `w`

`mkfs.ext4 /dev/sdb1`

We will now want to have this drive mount automatically on boot, to do this follow these commands.

`mkdir /images`

`nano /etc/fstab`

Edit the file so it looks like this:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/FOG/FOGSS2.PNG?raw=true)

NOTE: In the file you press tab after `/dev/sdb1`, `/images`, `ext4`, and `defaults` not just hit space.

Save the file. Run the command, `mount -a`, navigate to /images (`cd /images`), and run `ls -l` to make sure everything was done properly up to this points. You should see something like this:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/FOG/FOGSS3.PNG?raw=true)

You should now be all set and you drive should automatically mount to this directory on boot up.

We will now be using an unprivileged user to git clone the FOGProject repo (create normal user if you haven't already!)

`sudo yum install git -y`

`git clone https://github.com/FOGProject/fogproject.git`

When that finishes downloading, we will want to change selinux to be permissive as it can interfere with FOG service.

`sudo nano \etc\selinux\config`

Change\save the file so it looks like this, then reboot.

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/FOG/FOGSS4.PNG?raw=true)

When rebooted, log in as unprivileged user and run `sudo fogproject/bin/installfog.sh`

Say no to disabling the firewall. Redhat Based Linux Installation. Normal Installation. No to changing default network interface. No to setting up router address for DHCP. No for DHCP to handle DNS. No for using the FOG Server for DHCP service. No for additional language packs. Yes for HTTPS on our FOG Server. No for changing local hostname (should say fog.your.domain). 

Here is what it should look like before you hit yes to continue:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/FOG/FOGSS5.PNG?raw=true)

You will eventually find you self with a prompt to enter new database root password, enter a password and continue. You will eventually run into a prompt that says Press [Enter] when database is updated/installed do not hit enter but rather open another session as root onto the FOG VM via SSH and update the firewall so it looks like this via firewall-cmd:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/FOG/FOGSS6.PNG?raw=true)

Also, you will need to make sure your file permissions are correct for /images directory. Run these two commands and check to make sure the directory permissions look like this:

`chgrp fogproject /images/`

`chmod 775 /images/`

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/FOG/FOGSS7.PNG?raw=true)

Finally, we can now navigate to https://fog/fog/management/index.php to install/update our FOG Database. Click the button to complete the installation/update and then go to the log in screen. From here we will go back to our session on Fog and hit [Enter] as the database is now installed/updated. It will take a while to compile iPXE binaries. After it finishes compiling those, you can login with the default credentials here (https://fog/fog/management/) that will be given to you at the end of the installation in your SSH session (should be fog/password you will want to change this ASAP).

In the browser, login with the default credentials.When logged in you can go to the top of the site and hit users>List all users>Fog>Change Password. You will be able to change the default password here:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/FOG/FOGSS8.PNG?raw=true)

You have now successfully finished installing FOG!

## Capture and Deploy Images

On our Domain Controller, we will need to create option 66 and 67 in our DHCP Scope options. You can do this through the GUI. Should look something like this:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/DEPLOY/DEPLOYSS1.PNG?raw=true)

Next we will go back to our xUbuntu VM and invoke a PowerShell terminal via `pwsh`. Follow these commands in the PowerCLI terminal:

`$vserver="vcenter.nadeau.local"`

`Connect-VIServer($vserver)`

Enter Credentials

`$vm=Get-VM -Name xubuntu-wan`

`$snapshot=Get-Snapshot -VM $vm -Name "Based"`

`$vmhost=Get-VMHost -Name "super8.cyber.local"`

`$ds=Get-Datastore -Name datastore2-super8`

`$linkedname="{0}.linked" -f $vm.name`

`$linkedvm=New-VM -LinkedClone -Name $linkedname -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds`

`$newvm = New-VM -Name "xubuntu-20.04-base" -VM $linkedvm -VMHost $vmhost -Datastore $ds`

NOTE: This will take a while to clone your VM. When it finishes we will then take a base snapshot of the cloned VM and remove the temporary linked vm.

`$newvm | New-Snapshot -Name "Based"`

`$linkedvm | Remove-VM`

Move the newly created base xubuntu VM as well

`$newvm | Move-VM -Location BASE-VMs`

We can now create a capture VM off of our base image that we created by running these commands:

`$base_vm = Get-VM -Name xubuntu-20.04-base`

`$base_snapshot = Get-Snapshot -VM $base_vm -Name "Based"`

`$capturevm = New-Vm -Name "xubuntu-capture-target" -VM $base_vm -LinkedClone -ReferenceSnapShot $base_snapshot -VMHost $vmhost -Datastore $ds`

After the capture VM is created, DO NOT turn it on yet. We will need to do a few things first. First, lets go and edit settings of the VM in VCenter and go to VM Options>Boot Options>Check During the next boot, force entry into the BIOS setup screen and Save.

Then we will go and open https://fog/fog in your environment, log in using fog creds, go to images on the top of the web page and select "create a new image" in the image management page. We are going to set up our image like this: 

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/DEPLOY/DEPLOYSS2.PNG?raw=true)

Select Add when done and then go to "list all images" on the right when it is added. We will now go to vCenter and boot up our xUbuntu capture target. You will boot in the VM's BIOs and will want to change the boot order to look like this.

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/DEPLOY/DEPLOYSS3.PNG?raw=true)

Then go to exit and save & exit. You should now be booting up in a network boot. You will eventually be greeted with a FOG Project screen and will want to select the Quick registration and Inventory option and then Power Off the VM when you are greeted with the PXE boot screen again.  You should now be able to see the host you just took inventory of in the host management page.

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/DEPLOY/DEPLOYSS4.PNG?raw=true)
 

Under task click the capture button to begin prepping for capture. You will be redirected to the capture page where you can select the image you want to capture to via drop down menu (Host Image - xubuntu-20.04) Then Update. Then go back to list all hosts and click the capture button under task again for the host we want to capture. Confirm the task (you can use default options), and then navigate to the task management web page by clicking the task button on the top of the screen, when there it should look like this:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/DEPLOY/DEPLOYSS5.PNG?raw=true)

Go back to vCenter and go edit settings for your capture target xubuntu VM (boot options) and make sure it goes to BIOS on start up. We can now boot the capture vm up and go to its BIOs. Make sure it is set to boot with network boot still, then save and continue. It should start the capture. If you get something like this popping up on your screen with the storage location being 10.0.17.5:/images/dev/, it is a good sign:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/DEPLOY/DEPLOYSS6.PNG?raw=true)

After it finishes it will restart, you can power off the capture VM now. Go back to FOG to see if your image was successfully captures, on the image management page you should see this now if it captured successfully:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/DEPLOY/DEPLOYSS7.PNG?raw=true)

We will next create a new VM on vCenter that we will deploy this image out to. Make sure the VM is set up like this before you finish (No ISO required as we are deploying an image, BIOs bootup option selected, and thin provisioned drive as well)

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/DEPLOY/DEPLOYSS8.PNG?raw=true)

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/DEPLOY/DEPLOYSS9.PNG?raw=true)


Boot up the newly created VM now. Just like we did for the capture vm, make sure network boot is on top of the boot order, then save changes and exit.You will the be greeted with PXE boot and then eventually fog menu. To deploy image, go down to and select deploy image, insert your credentials, then select the xubuntu image (should be the only one up there right now). It will then start to deploy the image we captured earlier onto this VM.

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/DEPLOY/DEPLOYSS10.PNG?raw=true)

After this, it will successfully launch into your xUbuntu image. You now know how to capture and deploy images!

Since we already have a CentOS base VM, here is how we can create a capture VM for CentOS. Create a new PowerCLI session on xubuntu and run these commands:

`$vserver="vcenter.nadeau.local"`

`Connect-VIServer($vserver)`

Enter Credentials

`$base_vm=Get-VM -Name centos7.2009.base`

`$base_snapshot=Get-Snapshot -VM $base_vm -Name "Based"`

`$ds=Get-Datastore -Name datastore2-super8`

`$vmhost=Get-VMHost -Name "superx.cyber.local`

`$capturevm = New-Vm -Name "centos7-capture-target" -VM $base_vm -LinkedClone -ReferenceSnapShot $base_snapshot -VMHost $vmhost -Datastore $ds`

Then follow the same steps we did for the xUbuntu capture and deploy and you should be able to successfully have a centos7 image ready for deployment when needed.
