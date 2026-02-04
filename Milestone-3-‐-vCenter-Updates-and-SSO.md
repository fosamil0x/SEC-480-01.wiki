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


