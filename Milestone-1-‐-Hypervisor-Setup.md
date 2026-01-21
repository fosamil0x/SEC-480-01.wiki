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
