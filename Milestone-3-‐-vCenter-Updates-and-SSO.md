# vCenter Updates and SSO
## Walkthrough
### Getting Started
* First things first, from the last lab, you should have a new Datastore called 480-firstname, your ESXI server as a host, and your vms should have populated. I covered how to do this in my last lab, but in case you missed it, those instructions are available [here](https://github.com/fosamil0x/SEC-480-01/wiki/Milestone-2.2-%E2%80%90-vCenter#logging-in-and-making-your-datacenter).

* I also realized I forgot to add my supermicro server during my setup to my /etc/hosts file on my management box. This was a simple fix, as I opened the host file and added the IP of my server and my super7.luc.local server name. 
<img width="484" height="219" alt="image" src="https://github.com/user-attachments/assets/e709fe2b-90c7-4a21-b9a0-b2c7b33ff361" />

### Checking for updates
* Updating your ESXI server can take a while, but mine was already up to date. In order to check for updates, go to https://vcenter.name.local:5480 and login using your root credentials. On the menu on the left, go to Update and make sure your VM is updated. 
<img width="1252" height="744" alt="image" src="https://github.com/user-attachments/assets/a0fb292b-8e2e-4dfa-b082-fcc25e304120" />

