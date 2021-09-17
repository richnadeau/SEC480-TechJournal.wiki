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

Hit finish to complete the install when ready. After a while, you will eventually reach the Stage 2 completion screen. You can now navigate to https://vcenter.nadeau.local to get to the "Getting Started" Page.

## Getting Started in vCenter

When navigated to the vcenter web page, click Launch VSPHERE CLIENT (HTML5) and login as recently created admin account (administrator@vsphere.local). When logged in we are going to create a new datacenter by right-clicking "vcenter.nadeau.local" that has the green/yellow squares next to it and clicking New Datacenter... and naming it nadeau.local before adding it.

We will now begin to add hosts to this Datacenter, right-click the new "nadeau.local" datacenter that popped up and hit add host. Now add the host superx.cyber.local, next>root creds for superx,next>next>evaluation license, next>next>next>nadeau.local datacenter, next> Check summary then you can finish

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/VCENTER/VCENTERSS4.PNG?raw=true)

You should now be able to see you super8 ESXi and its VMs in your vSphere client now.