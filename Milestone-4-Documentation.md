# Milestone 4 - VCenter AD Integration, PowerCLI and Linked Clones

## Active Directory as an SSO Provider

We will now be adding your domain, nadeau.local in my case, as a SSO Provider. Log in as administrator@vsphere.local on VCenter. When logged in, drop down menu then click on administration to go to the administration page. Scroll down to "Single Sign On" and click "Configuration" underneath it. When on that page click on "Active Directory Domain". Select vcenter.nadeau.local and click "Add Domain".

Domain: yourdomain.local

Organizational Unit: (Leave Empty For Default)

Username: Domain Admin Account

Password: Domain Admin Password

After this is filled out correctly, hit join. We will now need to reboot vcenter to apply these changes. Navigate to https://vcenter.nadeau.local:5480 to get to the VMware Appliance Management page and log in there using Administator@vsphere.local creds (NOTE: You need to use https for this to work). When logged in go to actions on the top right, then reboot. (This will take some time)
