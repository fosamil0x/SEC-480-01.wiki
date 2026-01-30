# vCenter
## Walkthrough
### Getting Started

* Edit your mgmt box settings to point to a datastore ISO file. The file we used is the VMware-VCSA-all-8.0.0-20519528.iso from the cyber share drive. This is how we are going to setup VCSA in our environment.
<img width="768" height="541" alt="image" src="https://github.com/user-attachments/assets/b3874413-6bc6-48b2-b337-bde54c36a25b" />

* You may have to mount the drive from your Desktop. If that's the case, click on the icon for it and enter your password. Then open a terminal and run `cd /media/YourUsername/VMware\ VCSA/` to reach the new drive you added. Then use `cd vsca-ui-installer/lin64` to reach the installer. Finally, run the installer using `./installer --no-sandbox`. According to the video demo we got, they didn't use `--no-installer`, but the video is from a few years ago and I found a [couple articles](https://community.broadcom.com/vmware-cloud-foundation/discussion/vcenter-vcsa-ui-installer-wont-launch-for-some-linux-desktop-users) saying that the `--no-installer` flag is necessary and has no impact on the outcome. 
<img width="1090" height="903" alt="image" src="https://github.com/user-attachments/assets/f26ed9be-abe0-423e-9872-bc6248c8cf7e" />

* Once the installer window opens, hit Installed, then Next. Accept the terms and hit Next. For the deployment target, use the ESXI host address for your ESXI web client. If you are following along in this wiki, PLEASE don't steal my address. Add your root credentials.
<img width="1021" height="648" alt="image" src="https://github.com/user-attachments/assets/7be35cf5-e7d1-4635-aac5-e2cfeabea4d6" />