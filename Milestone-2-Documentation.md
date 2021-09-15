# Milestone 2 - AD
## Creating AD Server VM

Upload the ISOs to your datastore via rackstation and then you can create the VM on your ESXi. When creating new VM, Name it server19-gui, esxi 6.5, Guest OS family Windows, Microsoft Windows Server 2016 or later (64-bit)>Datastore2>2 CPUs, 4 GB of RAM, 40 GB Thin provisioned space, set it to VM Network for updates on the set up (we will switch this to WAN soon),  CD/DVD Drive Data ISO File pointing at Windows server datastore, add another HDD (40 GB thin provisioned)>Check summary then finish.

After the VM is created boot it up and wait for set up (may take a while).