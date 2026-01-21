# Hypervisor Setup

## General Steps
* Access the server console iKVM
* Boot to an ESXi8 Installer USB Stick. Use RUFUS to create the bootable USB, download from Microsoft store
* Install ESXi
* Configure the Management Network
* You may or may not get a DHCP assignment, regardless, use a static assignment based on the host IP given to you in the course IP spreadsheet
* Access the ESXi web interface
* Remove the IPMI interface connection *OPTIONAL*
* Configure any secondary datastores available
* You may have a secondary datastore that has existing files, VMs, or partitions. If so, please delete that datastore entirely and recreate
* Create a virtual 480-WAN
* Use ISOs & Networking demo above
* Deploy your cyber.local gateway system called 480-fw
* Deploy a 480-WAN based virtual machine (xubuntu-wan)

## Detailed Steps
### Rufus and ESXi Initial Setup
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

* Set your IP address and Hostname via the System Customization Menu (F2)
<img width="796" height="404" alt="image" src="https://github.com/user-attachments/assets/35b923ab-2fc2-49f6-be8f-cd39580eaa6e" />

* At this point, it should be accessible from the web (as long as your on the same network)
<img width="942" height="353" alt="image" src="https://github.com/user-attachments/assets/a33f9ceb-6a7a-470b-95ed-cbb121267727" />

### Configuring ESXi via Web Console

* Now that I can access my server via the web console, I added a new datastore using all of the default options. 
<img width="908" height="344" alt="image" src="https://github.com/user-attachments/assets/cad4ef44-aa14-4e22-8ba5-e6294c72066f" />

* From there, I created a virtual network. On Networking -> Virtual Switches, Add standard virtual switch. I named mine 480-internal and removed the uplink. 
<img width="1042" height="632" alt="image" src="https://github.com/user-attachments/assets/23cabedf-3ee7-4bb4-9539-70608fab24e6" />

* From there, I created a port group to the 480 switch with the same name.
<img width="841" height="222" alt="image" src="https://github.com/user-attachments/assets/40f29018-a4cf-4193-b6b0-155323af7460" />

* I then added a new folder for ISOs to my datastore2. Under Storage, select your datastore and add a directory called ISOs.
<img width="735" height="176" alt="image" src="https://github.com/user-attachments/assets/05da7258-db38-4f8a-b21f-bb255d9ac71d" />

* I made an ubuntu VM named 480-mgmt-luc. I used the guest OS family of Linux and OS version of ubuntu 64bit. I set the hard disk to thin provision (allows up to the required storage but does not automatically allocate all of it). I set it to have 2 CPUs, 3GB of RAM, and 30GB of storage. I also set the CD/DVD media to use the ubuntu ISO that I uploaded to datastore2. Lastly, I set it to the VM Network so I can do some initial setup.

* Next, make a new VM called 480-fw for your firewall stored on datastore2. Use the guest OS family of Linux and OS version of Linux 10 Debian 64bit. I set the hard disk to thin provision (allows up to the required storage but does not automatically allocate all of it). I also set the CD/DVD media to use the vyos ISO that I uploaded to datastore2. Additionally, I added a new network adapter for 480-internal.
<img width="987" height="701" alt="image" src="https://github.com/user-attachments/assets/3318c2ee-b553-4dac-ab80-dc2b255e27b3" />

* At this point, I have two VMs, two datastores (with ISOs on datastore2), and a new network and port group for 480-internal.
<img width="1035" height="473" alt="image" src="https://github.com/user-attachments/assets/4b26fc25-5c28-4450-92b8-c6b0984e49ef" />

### Configuring vyos 480-fw-luc
* The version of vyos from the ISO we were given is a rolling image, meaning that we need to install the image before proceeding with significant changes. Login using the default credentials (u:vyos p:vyos) and enter `install image` into the console. Go through the default options for everything (Yes, enter, etc). After going through that, reboot the system and log back into the console. Upon logging in, enter the following commands: configure

> show interfaces

> delete interfaces ethernet eth0 hw-id

> delete interfaces ethernet eth1 hw-id

> commit

> save

> set interfaces ethernet eth0 address dhcp

> set service ssh listen-address 0.0.0.0

> commit

> save

> exit

> poweroff

* After the VM is off, set the CD/DVD drive to Host Device in the VM settings and save the change. Now is also a good time to make a snapshot. Boot the machine up again and use the following commands:

> show interfaces

> configure

> delete interfaces ethernet eth0 address dhcp

> set interfaces ethernet eth0 address 192.168.3.X/24 # This is your fw-eth0 IP!!!

> commit

> save

> ping 192.168.3.250 # This is the default gateway for the Freeman lab. This should work at this point, so if it doesn't, check your cabling and addressing.

> set protocols static route 0.0.0.0/0 next-hop 192.168.3.250

> set interfaces ethernet eth0 description CYBERLAB

> set interfaces ethernet eth1 description 480-WAN

> set interfaces ethernet eth1 address 10.0.17.2/24 # This is your internal fw-eth1 IP. Everyone should have the same one since it's internal.

> set system name-server 192.168.4.4

> set system name-server 192.168.4.5

> set service dns forwarding listen-address 10.0.17.2

> set service dns forwarding allow-from 10.0.17.0/24

> set service dns forwarding system

> set nat source rule 10 source address 10.0.17.0/24

> set nat source rule 10 outbound-interface eth0

> set nat source rule 10 translation address masquerade

> set system host-name 480-fw-NAME

> commit

> save

* At this point, you should be able to ping google.com from your firewall VM.

### Configuring mgmt 480-mgmt-luc

* Open your MGMT VM and use the web browser to navigate to [this setup script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh)
<img width="933" height="669" alt="image" src="https://github.com/user-attachments/assets/0076c5b3-2995-4e06-a088-fd84f22189cb" />

* Use `sudo -i` to become a root user and then use `wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh` to pull the script onto your VM. Make it executable with `chmod +x ubuntu-desktop.sh` and run it using `./ubuntu-desktop.sh`. Let the script run, which may take a little bit.

* After this, I made a sudo user to have as a regular account for this VM. Use the following steps as root for that:

> adduser champuser # then add your password, I used Ch@mpl@1n!25 which is a default password for other cyber VMs

> usermod -aG sudo champuser

* Run `shutdown -h now` once the script has finished and the new user is created.
* Edit the settings to set the CD/DVD drive back to Host Device and save the change. Give it a second to save, then create a snapshot at this stage. After the snapshot is created, change the network adapter to be on the 480 network you created and boot the VM up again.