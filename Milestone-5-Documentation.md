# Milestone 5 - FOG

Turn your CentOS FOG VM on if it is not on already. It should receive an IP address from DHCP if everything is set up correctly so far. We will want to make our FOG VM have a static ip of 10.0.17.5 and make an A record with associated PTR record of it in our DNS. You can add DNS record by doing what we did before by SSH'ing into the Server. Using `nmtui` you can change the static address and change hostname to "fog" as well. Your nmtui should look something like this to change over:

(SS1)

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

(SS-2)