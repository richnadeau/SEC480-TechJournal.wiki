# Milestone 3 - vCenter

## Creating vCenter VM

First we have to get the vCenter ISO uploaded to our datastore. The ISO is in the rackstation fileshare and is named VMWare-VCSA-all-6.7.0...

After it finishes uploading to your datastore you will want to take a look in your xubuntu settings and mount the installer to its DVD Drive. Now navigate onto the VM, the installer should now be mounted. Open a terminal and navigate to /media/starlord/VMware VCSA/vcsa-ui-installer/lin64. Once there run the installer like this:

`./installer`

It will open a window with multiple options. Click Install>Next>Accept Terms, Next>Next>ESXi host - super8.cyber.local, HTTPS port - 443, usernam/pass - ESXi root/pass, next, Accept certificate>VM name - vcenter, root password - strong root password, next>Deployment Size - Tiny, Storage Size - Default, next>select datastore2, enable thin disk mode, next> Network - 480-WAN, FQDN - vcenter.nadeau.local, IP Address - 10.0.17.3, Mask 24,  Gateway 17.2, DNS 17.4, next> Check summary

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/VCENTER/VCENTERSS1.PNG?raw=true)
![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/VCENTER/VCENTERSS2.PNG?raw=true)

When vCenter finishes stage 1 of deployment process, hit continue to start stage 2 of it. Hit next>time sync mode - sync with NTP servers [pool.ntp.org],next>Create New SSO Domain, vsphere.local, admin/pass, next>uncheck join CEIP, next>Check final summary

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/VCENTER/VCENTERSS3.PNG?raw=true)

Hit finish to complete the install when ready.