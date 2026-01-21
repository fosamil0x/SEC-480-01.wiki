# Hypervisor Setup

## General Steps
* Access the server console iKVM
* Boot to an ESXi8 Installer USB Stick
* Use RUFUS to create the bootable USB, download from Microsoft store
* You may also use alternatives like Ventoy or BalenaEtcher 
* Install ESXi
* Configure the Management Network
* You may or may not get a DHCP assignment, regardless, use a static assignment based on the host IP given to you in the course IP spreadsheet
* Access the ESXi web interface
* Remove the IPMI interface connection
* This is optional, we currently have enough interfaces on our switches in the course rack for everyone to leave in the IPMI connection if you choose.
* Configure any secondary datastores available
* You may have a secondary datastore that has existing files, VMs, or partitions. If so, please delete that datastore entirely and recreate
* Create a virtual 480-WAN
* Use ISOs & Networking demo above
* Deploy your cyber.local gateway system called 480-fw
* Deploy a 480-WAN based virtual machine (xubuntu-wan)

## Detailed Steps
### Rufus and Installing ESXi
* Download Rufus from the Windows store. This requires admin privs, so get help from a professor or a member of the DevOps team at Leahy.
* Plug in a USB stick to your computer and open Rufus. Select an ISO (the ESXi ISO) to add to the USB stick. Hit start and allow it to run.
* Plug in the USB to your server and access your server via IPMI. Use your assigned IP address and credentials. 
* Navigate to Remote Control -> iKVM/HTML5 and open your server. On your server, select power control and then restart the server. Once it boots, hit the virtual keyboard and use F11 to get to the boot menu
<img width="945" height="805" alt="image" src="https://github.com/user-attachments/assets/92d7e29c-62f9-444d-9c9a-6362c09b763d" />
* I had to wipe my server because the last user didn't do it. I used the gparted ISO instead of the ESXI ISO to do this. Select the default options and English when booting Gparted. After that, you should see the menu below:
<img width="784" height="536" alt="image" src="https://github.com/user-attachments/assets/0c931f72-ae3d-462b-8ee2-4ff4013afdf5" />
* Clear all drives except for your USB. Then use the checkmark to apply the changes.
<img width="770" height="236" alt="image" src="https://github.com/user-attachments/assets/599cbc5f-6a97-4cae-b15a-70909548b462" />
* Now that that's done, add the ESXI Installer to your USB via Rufus. This overwrote my gparted data, which is fine. Plug the USB back into the server and use F11 again to boot into the USB. This should bring up the VMWare ESXi loading screen.
<img width="1001" height="888" alt="image" src="https://github.com/user-attachments/assets/1fecc2be-808c-43e9-ad1d-92000e5d1355" />
* Set a root password. DO NOT FORGET THIS PASSWORD. From there, confirm the install.
<img width="775" height="502" alt="image" src="https://github.com/user-attachments/assets/f4e0ab22-46f7-4597-83d4-3d8ef0e13186" />

