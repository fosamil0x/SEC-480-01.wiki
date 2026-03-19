# Milestone 7 - Deploying & Post Provisioning of BlueX Linux Servers
## Walkthrough
### 7.1 Create a Rocky 9.1 (9.7) Base VM
<img width="1243" height="695" alt="image" src="https://github.com/user-attachments/assets/3747ff4d-3519-4354-9d16-97867f0b04a9" />

* I grabbed a Rocky 9.7 Minimal ISO from their official site [from here](https://rockylinux.org/download?arch=x86_64). I then made a new vm called rocky.base with 2cpu, 2GB ram, 25GB thin provisioned storage, and put it on my 480-internal network.

<img width="1265" height="512" alt="image" src="https://github.com/user-attachments/assets/b3b56c7e-3b2f-4fd4-a7f6-3bcccf49a463" />

* I set up the root user and also created a deployer user that I gave admin privs.

<img width="1209" height="748" alt="image" src="https://github.com/user-attachments/assets/155e95d7-0f74-4ba0-8015-eff1195c1fed" />
* I also was having issues with networking on this box. It turns out that my DHCP scope was broken (even though it worked before break?) and it lost it's router and dns server. I went through the GUI to delete the broken scope and make a fresh one with the same settings as I used in Milestone 4. This fixed my issues just fine and I was able to move forward.

* I installed wget so that I could pull a sys-prep script from [this site](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh).
<img width="1221" height="317" alt="image" src="https://github.com/user-attachments/assets/f99674b3-9fcf-4d5e-965a-c26c97292256" />

* I then pulled the script, made it executable, and ran it. I forgot to add sudo so it failed, but be sure to run it with sudo. This may take a bit of time because it's installing and removing a few things, so be patient and let it do it's thing. You'll know it's done when the box shuts off. From that point, I made a snapshot called "base". 

<img width="1029" height="414" alt="image" src="https://github.com/user-attachments/assets/52dc2330-0904-4598-9a07-0be5095b65fc" />

* This concludes 7.1 - Create a Rocky 9.1 (9.7) Base VM

### 7.2 - Static Route for Blue and 480 Over 480-fw-luc and DHCP on fw-blue7-luc
<img width="1366" height="870" alt="image" src="https://github.com/user-attachments/assets/ea2c5d69-3026-4a3f-bf6b-788eaf20e322" />

* I SSH'd to my vyos firewall from my mgmt box and set a rule using `set protocols static route 10.0.5.0/24 next-hop 10.0.17.200`. I then committed and saved my changes.
* I then created two files for setting up DHCP on my fw-blue7-luc box. These files were used by ansible to set up that DHCP scope.
* [Playbook](https://github.com/fosamil0x/SEC-480-01/blob/main/ansible/vyos-blue7.yml) - This is the playbook that I used, which sets up the dhcp service using commands.
* [Inventory YML](https://github.com/fosamil0x/SEC-480-01/blob/main/ansible/inventories/fw-blue7-luc-inv.yml) - This is a new inventory file that I created which uses .yml instead of .txt. This is to help future proof things a little and just make things run better overall. 
* NOTE: Credit for both of these files goes to the Green Mountain Cyber video available [here](https://drive.google.com/file/d/16QN_pd2rrV74KRyWNKC_vKtoY1qEoiMB/view). This video shows the syntax for both of those files but from the instructor's environment. 

* After running the playbook, I used my driver file and 480-utils file to create new linked clones (rocky-1, rocky-2, and rocky-3), set them to the blue7-lan that I created last lab, and start the linked clones. After letting things get addresses, I ran get-ip from my 480-utils from each of my boxes and saw that DHCP addresses were assigned properly for those boxes from the blue7 DHCP scope, as shown below:
<img width="1722" height="1738" alt="image" src="https://github.com/user-attachments/assets/aed0a928-2cd2-4b24-a95b-0dba09e561e2" />

* This concludes 7.2 - Static Route for Blue and 480 Over 480-fw-luc and DHCP on fw-blue7-luc

### 7.3 - Post Provisioning Rocky-1-3 with Ansible
* I created an SSH key by running `ssh-keygen -t rsa` as my luc-480 user. I copied the public key that was generated into a new inventory file for linux systems so that I could have a passwordless ssh user set up.

* I then created two files for setting up the rocky-X VMS . These files were used by ansible to make a few changes to each box.
* [Playbook](https://github.com/fosamil0x/SEC-480-01/blob/main/ansible/rocky-playbook.yml) - This is the playbook that I used, which sets up the passwordless SSH user, IPs, sudoers stuff, and hostname using commands.
* [Inventory YML](https://github.com/fosamil0x/SEC-480-01/blob/main/ansible/inventories/linux.yaml) - This is a new inventory file that I created which uses .yml instead of .txt. This is to connect to those rocky-X VMs and make the changes needed. 
* NOTE: Credit for both of these files goes to the Green Mountain Cyber video available [here](https://drive.google.com/file/d/1KwNME-Vji3SvGrjl3CP8-dHzcFQDTCjP/view). This video shows the syntax for both of those files but from the instructor's environment.

<img width="1722" height="1738" alt="image" src="https://github.com/user-attachments/assets/b900aa8a-4245-4161-8697-e4276627a767" />

* The screenshot above shows the NEW IP's for each of the boxes. 

<img width="1046" height="270" alt="image" src="https://github.com/user-attachments/assets/ef39fd9e-d8db-4c24-9dd9-58533ee6f53e" />

* This screenshot shows that I can ssh and then sudo to root without a password!

* This concludes 7.3 - Post Provisioning Rocky-1-3 with Ansible.


### 7.4 - Post Provisioning Ubuntu-1 and -2 with Ansible
* I created an SSH key by running `ssh-keygen -t rsa` as my luc-480 user. I copied the public key that was generated into a new inventory file for linux systems so that I could have a passwordless ssh user set up.

* I then created two files for setting up the Ubuntu-X VMS . These files were used by ansible to make a few changes to each box.
* [Playbook](https://github.com/fosamil0x/SEC-480-01/blob/main/ansible/ubuntu-playbook.yml) - This is the playbook that I used, which sets up the passwordless SSH user, IPs, sudoers stuff, and hostname using commands for the ubuntu servers.
* [Inventory YML](https://github.com/fosamil0x/SEC-480-01/blob/main/ansible/inventories/linux.yaml) - This is a new inventory file that I created which uses .yml instead of .txt. This is to connect to those ubuntu-X VMs and make the changes needed. 
* NOTE: Credit for both of these files goes to the Green Mountain Cyber video available [here](https://drive.google.com/file/d/1KwNME-Vji3SvGrjl3CP8-dHzcFQDTCjP/view). This video shows the syntax for both of those files but from the instructor's environment. The ubuntu one is a little different, but it's very similar.

* NOTE: After a ton of troubleshooting, I tried a ton of different things but kept getting different errors. I ended up manually creating the 480 file under /etc/suders.d for both ubuntu-1 and ubuntu-2. I then removed those two blocks from my ansible playbook and moved forward. Everything else worked properly. I think the main issue was that ubuntu 25.10 expects users to write files using `sudo visudo`, but ansible doesn't do that. I will put those blocks back in my script before I upload them, but otherwise I couldn't get it to work.

* Specifically, on both of the ubuntu boxes, I ran `sudo visudo /etc/sudoers.d/480` and put `deployer ALL=(ALL) NOPASSWD: ALL`. I then saved the file and removed the sudoers.d content from my playbooks and ran them again. This was the only way that I could get things to work. In retrospect, I would have done this before taking a base snapshot so that the new clones that are being created have a passwordless ansible user built in and ready to go. 

<img width="900" height="408" alt="image" src="https://github.com/user-attachments/assets/1c44c2d7-78fa-4023-9816-31a8c112aeac" />

* The screenshot above shows the NEW IP's for each of the boxes. 

<img width="679" height="403" alt="image" src="https://github.com/user-attachments/assets/2a6a7313-8339-484f-a295-d31a1a34ca58" />

* This screenshot shows that I can ssh and then sudo to root without a password!

* This concludes 7.4 - Post Provisioning Ubuntu-1 and -2 with Ansible.