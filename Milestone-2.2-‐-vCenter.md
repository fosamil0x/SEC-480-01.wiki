# vCenter
## Walkthrough
### Getting Started
* Edit your mgmt box settings to point to a datastore ISO file. The file we used is the VMware-VCSA-all-8.0.0-20519528.iso from the cyber share drive. This is how we are going to setup VCSA in our environment.
<img width="768" height="541" alt="image" src="https://github.com/user-attachments/assets/b3874413-6bc6-48b2-b337-bde54c36a25b" />

* You may have to mount the drive from your Desktop. If that's the case, click on the icon for it and enter your password. Then open a terminal and run `cd /media/YourUsername/VMware\ VCSA/` to reach the new drive you added. Then use `cd vsca-ui-installer/lin64` to reach the installer. Finally, run the installer using `./installer --no-sandbox`. According to the video demo we got, they didn't use `--no-installer`, but the video is from a few years ago and I found a [couple articles](https://community.broadcom.com/vmware-cloud-foundation/discussion/vcenter-vcsa-ui-installer-wont-launch-for-some-linux-desktop-users) saying that the `--no-installer` flag is necessary and has no impact on the outcome. 
<img width="1090" height="903" alt="image" src="https://github.com/user-attachments/assets/f26ed9be-abe0-423e-9872-bc6248c8cf7e" />

### Stage 1
* Once the installer window opens, hit Installed, then Next. Accept the terms and hit Next. For the deployment target, use the ESXI host address for your ESXI web client. If you are following along in this wiki, PLEASE don't steal my address. Add your root credentials.
<img width="1021" height="648" alt="image" src="https://github.com/user-attachments/assets/7be35cf5-e7d1-4635-aac5-e2cfeabea4d6" />

* Hit next and allow it to check the certificate. It should say Validating, and then bring you to this screen.
<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/1fb93604-1b2f-488e-a1c8-70daaef09a54" />

* Make sure you have your nslookup working for the vcenter record you set up in the previous lab. Open a new terminal window (leave the other one open) and run `nslookup 10.0.17.3`. This should return your vcenter box as shown below:
<img width="920" height="543" alt="image" src="https://github.com/user-attachments/assets/33a99cf6-2162-4c00-949c-8e04c2b22ac6" />

* Stick with Tiny for the deployment size and hit Next. Then choose the datastore that you added in week 1 (if you added it) and be sure to hit Enable Thin Disk Mode. 
<img width="1018" height="616" alt="image" src="https://github.com/user-attachments/assets/1156dec1-6297-47b5-a45e-3d1e66e9fb6b" />

* Set the network to 480-internal and add the IP address of the vCenter record you created (10.0.17.3). Set the subnet mask/prefix length to 24, default gateway to your VYOS firewall (10.0.17.2), and your DNS server to your dc1 box (10.0.17.4). 
<img width="1017" height="749" alt="image" src="https://github.com/user-attachments/assets/c3821afe-e67b-4bc1-b93e-b9f7507f779e" />
<img width="1009" height="705" alt="image" src="https://github.com/user-attachments/assets/c81b8aa7-bf27-4d67-9b3a-de9a47fa8921" />

* Be sure that your summary has all of the correct names and addresses. If that's the case, go ahead and hit finish and then go get some coffee. This took about 5 minutes.

* Once it's done, you should get to this screen showing that Stage 1 is complete
<img width="1027" height="693" alt="image" src="https://github.com/user-attachments/assets/ead92ecf-364f-498c-a5bd-58bee308d459" />

### Stage 2
* After hitting Continue on the end of the Stage 1 screen, you should be brought to the Setup Wizard for Stage 2. 
<img width="1036" height="752" alt="image" src="https://github.com/user-attachments/assets/a6256c8c-15ee-4e0b-b254-9fe576691125" />

* Hit next and begin the vCenter Server Configuration. Set the "Time synchronization mode" to "Synchronize time with the NTP servers". For the server, enter "pool.ntp.org" without quotes. Leave SSH alone for now. 
<img width="1022" height="480" alt="image" src="https://github.com/user-attachments/assets/bf050386-45ab-40f3-b835-335a2752b898" />

* It may prompt you to login. Do this with the credentials you set up in Stage 1.

* On the SSO Configuration page, set the "Single Sign-On domain name" to "vsphere.local" without quotes. Leave the username as the default, and set a password (recommended to use the same one as the root password you set in Stage 1).
<img width="1008" height="696" alt="image" src="https://github.com/user-attachments/assets/bb8db00d-e3be-4b6f-af05-df0187828c7c" />

* On the CEIP page, uncheck the Join box. Hit next.

* This should bring you to the next summary page. Your results should look identical aside from the hostname. 
<img width="1001" height="667" alt="image" src="https://github.com/user-attachments/assets/56a24740-09a1-40c5-9f22-869da4ef74e0" />
<img width="805" height="376" alt="image" src="https://github.com/user-attachments/assets/ec07bd2a-d616-47b4-8145-6b0bffcd039f" />

* Hit finish and allow the install to complete. This may also take some time. I started at 12:05pm and it finished at 12:19pm. 

### Logging in and Making your Datacenter
* Once it ends, it'll show a complete screen with the server address to connect to. In a web browser, open that page (or open Firefox if it gives you the error it gave me) and navigate to vcenter.Name.local. Login with your administrator@vsphere.local username and password.
<img width="1069" height="709" alt="image" src="https://github.com/user-attachments/assets/d83ef404-c470-4014-b1cd-1ade144a64dc" />

This should bring you to the vSphere Client page. On this page, right click on your domain and click "New Datacenter". Name it 480-yourname.
<img width="480" height="323" alt="image" src="https://github.com/user-attachments/assets/dae0153a-fc31-4f1a-a2ad-bc10089489bd" />

* These datacenters can hold hosts or clusters of hosts. We're going to add our server to the 480-yourname datacenter. Right click on the datacenter and hit Add Host. This should pull up the add host screen. Add the IP address of your ESXI server (192.168.3.XXX)
<img width="861" height="248" alt="image" src="https://github.com/user-attachments/assets/4b1c4f81-4f99-455f-8360-ff3f0c4d8972" />

* On Connection Settings, add your credentials for that server. Pass through the security alert with Yes. 

* If everything has worked up to this point, you should see your server's info on the Host Summary page. 
<img width="931" height="434" alt="image" src="https://github.com/user-attachments/assets/3abcca0e-7869-4b70-ab36-a323dbab289d" />

* Click Next on the Assign License page. Stick with the defaults for Lockdown Mode and VM Location as well.

* Review the Ready to Complete page and ensure your information looks correct. If it is, hit Finish.
<img width="1130" height="527" alt="image" src="https://github.com/user-attachments/assets/edadfd87-e5c0-4b56-985f-0d896ec15ce9" />

* It may say disconnected for a few seconds, which is normal. Give it a moment and then you should be able to see all your VMs populate!
<img width="814" height="506" alt="image" src="https://github.com/user-attachments/assets/45911a18-f95a-4bad-a6b9-cd3c536198ee" />

