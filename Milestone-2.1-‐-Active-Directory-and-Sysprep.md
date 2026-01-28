# Active Directory
## Walkthrough
### Installing Win Srv 2019 for a Sysprepped AD
* Create a VM with 2cpu, 4GB of RAM, 90GB of storage, and on the VMNetwork. I named mine 480-addc-luc.
<img width="466" height="316" alt="image" src="https://github.com/user-attachments/assets/eae37b82-39c1-4216-936d-23664eb5fc10" />

* Be sure to select Desktop Experience during the install process. 
<img width="888" height="631" alt="image" src="https://github.com/user-attachments/assets/df6ddade-dc5f-47ae-be43-97c811d6ec1c" />

* Select Custom for the install type and install it on the drive you added during the VM configuration.
<img width="668" height="369" alt="image" src="https://github.com/user-attachments/assets/b0cf9fb3-4220-4a36-b780-9a5f1b975ccc" />
<img width="845" height="443" alt="image" src="https://github.com/user-attachments/assets/09c99c5f-93a5-418a-83dd-995a247e96a7" />

* Once you have completed this part of the install, you should reach a window asking to set the default password. At this point, we do NOT want an admin password. Use _CTRL+SHIFT+F3_ to enter audit mode. You should reach the desktop after it loads. I hit Yes on the networks tab and I left the System Preparation Tool alone.
<img width="1003" height="796" alt="image" src="https://github.com/user-attachments/assets/eec9d8be-32be-4085-a02a-2d0d7cd0c1c7" />

* Open Powershell and enter sconfig
<img width="636" height="554" alt="image" src="https://github.com/user-attachments/assets/01623b94-4412-4517-9aef-b3257a7e8556" />

* At this menu, select 5 and change updated to manual. Then select 9 and change timezone to Eastern. **Do these changes BEFORE installing updates.** Lastly, and definitely not least, install all updates using 6. The updates require internet, which is why we used VMNetwork and selected Yes when the network tab popped up on the desktop.
<img width="990" height="620" alt="image" src="https://github.com/user-attachments/assets/9e85e554-2b2c-4c79-8682-b79863fe25e5" />

* This is also going to require multiple restarts. Pay attention but don't let it bug you too much.

* Install VMWare tools from the ESXI console. Either use Actions or use the popup. From Actions, go to Guest OS, then Install VMware Tools. Then on the desktop, run the setup executable. Run through the default settings and restart the machine when it prompts it.
<img width="1009" height="457" alt="image" src="https://github.com/user-attachments/assets/803d56c9-a445-414e-b42d-399708adcf68" />

* After installing all updates and installing VMware tools, use wget to pull (this script)[https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1] to your machine. Run these commands line by line and be sure to keep an eye out for the commented lines because those are still useful. Remove the # from all but the 3rd line. Set a password ($pw) after the `$pw = Read-Host -AsSecureString` line is read. 
<img width="857" height="362" alt="image" src="https://github.com/user-attachments/assets/ea6ea3bd-2bd3-457e-a0fa-33c249b202f7" />


