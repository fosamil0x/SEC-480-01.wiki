# vCenter Updates and SSO
## Walkthrough
### Getting Started
* First things first, from the last lab, you should have a new Datastore called 480-firstname, your ESXI server as a host, and your vms should have populated. I covered how to do this in my last lab, but in case you missed it, those instructions are available [here](https://github.com/fosamil0x/SEC-480-01/wiki/Milestone-2.2-%E2%80%90-vCenter#logging-in-and-making-your-datacenter).

* I also realized I forgot to add my supermicro server during my setup to my /etc/hosts file on my management box. This was a simple fix, as I opened the host file and added the IP of my server and my super7.luc.local server name. 
<img width="484" height="219" alt="image" src="https://github.com/user-attachments/assets/e709fe2b-90c7-4a21-b9a0-b2c7b33ff361" />

### Checking for updates
* Updating your ESXI server can take a while, but mine was already up to date. In order to check for updates, go to https://vcenter.name.local:5480 and login using your root credentials. On the menu on the left, go to Update and make sure your VM is updated. 
<img width="1252" height="744" alt="image" src="https://github.com/user-attachments/assets/a0fb292b-8e2e-4dfa-b082-fcc25e304120" />

### Setting NTP Servers
* Your NTP server should already be set up correctly on vCenter, so I checked to make sure windows was also pulling from the same place. The commands below should help you figure this out:
1. See full config using `w32tm /query /configuration`. You should see the following info under [Time Providers]
<img width="420" height="316" alt="image" src="https://github.com/user-attachments/assets/7630d69f-5db3-4ff4-97b5-08c34fdcad76" />

2. Set it to the correct pool.ntp server using `w32tm /config /manualpeerlist:"0.pool.ntp.org 1.pool.ntp.org" /syncfromflags:manual /update`
3. Reset it using `w32tm /resync`
<img width="653" height="144" alt="image" src="https://github.com/user-attachments/assets/7b1da529-0a7a-47a4-b616-950add514a4b" />

<img width="497" height="568" alt="image" src="https://github.com/user-attachments/assets/a8adf65e-61a8-43c7-a2c4-8b9ee58e3e24" />

### Domain Joining vCenter
* On your mgmt box, navigate to vcenter.yourname.local. Using the menu on the left side, navigate to Administration > Single Sign On > Configuration. Then go to Active Directory Domain under Identity Provider and hit Join AD. 
<img width="1204" height="632" alt="image" src="https://github.com/user-attachments/assets/079d8a8b-fda7-4ac9-83a6-0bdf0c4faf21" />

* Add your credentials and hit Join. That should only take a second to work, but you have to Acknowledge and reboot the box, which may take a while. This can be done in ESXI or you can access it over port 5480 and hit Actions > Reboot.
<img width="571" height="375" alt="image" src="https://github.com/user-attachments/assets/80c6f5f8-a2a7-4c4e-9828-7867beb7fd28" />

<img width="1170" height="365" alt="image" src="https://github.com/user-attachments/assets/13ce459c-9c87-4c8e-a861-70f67ec1830d" />

* Give it plenty of time to reboot, and then log back in with your admimnistrator@vsphere.local credentials. Go back to the Administration > Single Sign On > Configuration menu and click on Add from the Identity Source menu. Your domain name should populate.
<img width="1200" height="674" alt="image" src="https://github.com/user-attachments/assets/c1bc1379-19f0-4794-81c4-868be777f74e" />

* With your domain fully added, we can add your Domain Admin account to the Administrator group for vCenter. Under Administration > Access Control > Global Permissions, hit Add. Then select your domain, add your domain admin username, and give it the Administrator role. Additionally, you can add the Domain Admins group to the Administrator role and propagate it to children of that group. 
<img width="897" height="431" alt="image" src="https://github.com/user-attachments/assets/633f34c5-3b6c-42b5-9f7f-3e87e8744267" />

<img width="880" height="475" alt="image" src="https://github.com/user-attachments/assets/2b9d03f5-4864-47d8-b542-b0413f7a46e6" />

* At this point, you should be able to login to that domain admin account. 
<img width="1098" height="352" alt="image" src="https://github.com/user-attachments/assets/7e25afa0-c694-4821-b7ce-af00c12aad57" />

* I still had an issue where I couldn't view the SSO Configurations when I was logged in under my domain admin, even with those privileges set. It turns out that I had to add the user to the Administrator group a bit more directly. I found a [guide](https://knowledge.broadcom.com/external/article/391733/users-with-administrator-role-unable-to.html) that covers how to do it, but the steps are pretty simple:
1. Log in to the vSphere Client using the administrator@vsphere.local account or another account that is already a member of the SSO domain's "Administrators" group.
2. Navigate to Menu > Administration.
3. Under Single Sign On, click on Users and Groups.
4. Select the Groups tab.
5. Ensure the correct domain (e.g., vsphere.local) is selected.
6. Find and select the Administrators group.
7. Click Edit (or an equivalent option like "Add Members," depending on the UI version).
8. Add the desired SSO user or SSO group (that already has the vCenter Administrator role) to this "Administrators" group.
9. Save the changes.

After that, everything was in order.
<img width="1202" height="443" alt="image" src="https://github.com/user-attachments/assets/d4029979-229d-4686-8f44-383922138000" />

<img width="1068" height="720" alt="image" src="https://github.com/user-attachments/assets/2a553215-b262-4cd5-af26-d985e4d4e48e" />
