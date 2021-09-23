# Milestone 4 - VCenter AD Integration, PowerCLI and Linked Clones

## Active Directory as an SSO Provider

We will now be adding your domain, nadeau.local in my case, as a SSO Provider. Log in as administrator@vsphere.local on VCenter. When logged in, drop down menu then click on administration to go to the administration page. Scroll down to "Single Sign On" and click "Configuration" underneath it. When on that page click on "Active Directory Domain". Select vcenter.nadeau.local and click "Add Domain".

Domain: yourdomain.local

Organizational Unit: (Leave Empty For Default)

Username: Domain Admin Account

Password: Domain Admin Password

After this is filled out correctly, hit join. We will now need to reboot vcenter to apply these changes. Navigate to https://vcenter.nadeau.local:5480 to get to the VMware Appliance Management page and log in there using Administator@vsphere.local creds (NOTE: You need to use https for this to work). When logged in go to actions on the top right, then reboot. (This will take some time)

When it boots back up and you can connect to the vcenter login page again. Log in as administrator@vsphere.local and go back to administration>SSO>Configuration. Go to identity sources this time and add identity source. It should look like this if everything was done correctly so far.

(SS-1)

Make sure to set as default after it is added as well so you don't have to specify domain every time you login. Next we will go to administration>SSO>Users and Groups. Next, select Groups, scroll down till you see the administrators group and click on it, then click add members. On this page, next to add members make sure to select your domain in the drop down menu before searching for your domain admin group to add. It should look like this before you hit save:

(SS-2)

Test to make sure your domain admin account can login and has permissions. When logged in, your screen should be able to look like this:

(SS-3)

## Licensing vCenter and superx
