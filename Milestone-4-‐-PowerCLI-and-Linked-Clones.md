# PowerCLI and Linked Clones
## Walkthrough
## 4.2
### Installing Dependinces on MGMT
* The following commands allowed me to prep my MGMT VM for this lab:
```
sudo apt install sshpass python3-paramiko git remmina onboard
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```
* Next, run the following commands to set up your ansible config
```
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```
* Next, install powershell using `sudo snap install powershell --classic` and run it using `pwsh`. Additionally, we can check the version using `Write-Host $PSVersionTable`.
<img width="658" height="237" alt="image" src="https://github.com/user-attachments/assets/747308d2-affa-4771-aa91-cf913b35b1c6" />

* Lastly, run the following commands to get the PowerCLI tools we need and set a few configs.
```
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```
<img width="645" height="307" alt="image" src="https://github.com/user-attachments/assets/1671516d-b0ab-4a3f-90a4-bf3da2364f53" />

### Connecting over Powershell to vCenter
* Connect to your vCenter Server over Powershell. In a Powershell window, define your server as a variable using `$vcenter="vcenter.firstname.local"` and connect using `Connect-VIServer -Server $vcenter`. This will prompt a login, which should be successful after providing your adm@name.local account credentials.
<img width="455" height="259" alt="image" src="https://github.com/user-attachments/assets/a00da784-1504-4007-b22f-e037a3f48075" />

### Extracting Snapshots to Create New Base VMs
* Before creating things, here are some commands that may be helpful for identifying things in your environment:

> See VM Names using `Get-VM`

> See VM Host info using `Get-VMHost`

> See Datastore info using `Get-DataStore`

* Use the following code to create a new base VM from a snapshot. Enter things line by line and substitute your own information as needed
```
#Source VM
$vm=Get-VM -Name NameOfVMGoesHere #this should be something like 480-device-firstname if you followed my previous labs
$snapshot = Get-Snapshot -VM $vm -Name "SnapshotNameGoesHere" #snapshot name should be "base"
$vmhost = Get-VMHost -Name "Your.ESXI.Server.IP" #IP that you connect to for accessing your ESXI server
$ds=Get-DataStore -Name DatastoreNameGoesHere #Datastore you created at the start of the semester if you were able to, otherwise just use datastore1
$linkedname = "{0}.linked" -f $vm.name
#Create the tempory VM
$linkedvm = New-VM -LinkedClone -Name $linkedname -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
#Create the Full VM
$newvm = New-VM -Name "OSofVMYou'reMaking.base" -VM $linkedvm -VMHost $vmhost -Datastore $ds #this may be slow, don't sweat it
#Make a new Snapshot of that VM
$newvm | new-snapshot -Name "base"
#Delete the temporary linked clone
$linkedvm | Remove-VM
```
* Complete these steps for dc1, fw, and mgmt. I would highly recommend going slow through this to avoid headaches later! It also may help to run `Get-VM` between the last few steps to make sure things look right. At the end, you should see your new three *.base VMs, your regular VMs, and your vCenter server after running `Get-VM`
<img width="828" height="559" alt="image" src="https://github.com/user-attachments/assets/6315d4d5-f02f-4985-ad5f-bc3e11c88068" />

## 4.3
### Prepping an Ubuntu Server Base VM
* Although we just made a bunch of VMs and Clones, we aren't quite done yet. Create an Ubuntu server using [this guide](https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server/). Long story short, get an ISO of Ubuntu Server (not desktop) from the ISO folder from your course, which should be on the cyber share drive. Give it 2 CPU, 2GB Ram, 20GB Storage Thin Provisioned, and the correct ISO.
<img width="924" height="763" alt="image" src="https://github.com/user-attachments/assets/4721753e-895f-4dce-9d84-bc68aa4b15a8" />

* Power it on and do the default settings where it's applicable. Create a username and password. I created a deployer user with the same credentials as we did for the Windows dc1 server we created a week or two ago. On the screen that allows you to install OpenSSH, select it. Don't use any of the snap options. 
<img width="1136" height="380" alt="image" src="https://github.com/user-attachments/assets/26c730d4-f4b9-43a6-9004-ee8271778cee" />

<img width="937" height="310" alt="image" src="https://github.com/user-attachments/assets/ec225c82-7ac3-4f8b-9643-b36e24da637b" />

* Eventually, you'll reach a screen saying "Installation Complete!". From here, you can cange the Datastore/ISO to Host Device in the settings on ESXI Host Client and restart the box. After restarting, open the VM, login, and use [this script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh) to prep the machine. I ran the script over SSH from my MGMT box to my deployer@ubuntu.server.ip.here machine. 

* IMPORTANT!! For some reason, my Netplan was broken and it still had dhcp6 and a MAC address (???) in it. REMOVE BOTH of those things. The screenshot below shows what a netplan should look like for this box.

Lastly, power down the box and take a snapshot called "base".
<img width="1333" height="787" alt="image" src="https://github.com/user-attachments/assets/2145e01e-e47c-435a-8a48-f74ad04a9960" />

<img width="794" height="577" alt="image" src="https://github.com/user-attachments/assets/8b475469-e8b7-45da-96b4-d78684a4aa39" />

<img width="558" height="631" alt="image" src="https://github.com/user-attachments/assets/ec2fa385-50dc-4d2c-81a2-c50461ad9661" />

* Once that was done, I made a "basevm" folder and a "prod" folder in my vSphere Client from my MGMT box. I put my currently running VMs in prod and my base VMs, including that ubuntu server we just made, in base. I also had a Discovered VMs folder, which autopopulated but I don't think it's an issue. 
<img width="708" height="517" alt="image" src="https://github.com/user-attachments/assets/4d89b9fe-a946-42aa-8a62-e8c4c446b0bf" />

* Now the process is basically the same as before with creating linked clones, but instead we used the following code to just make the new VM.
```
#Source VM
$vm=Get-VM -Name NameOfNewUbuntuServerVMGoesHere #this should be something like ubuntu-25.10-server.base if you did what I did
$snapshot = Get-Snapshot -VM $vm -Name "SnapshotNameGoesHere" #snapshot name should be "base"
$vmhost = Get-VMHost -Name "Your.ESXI.Server.IP" #IP that you connect to for accessing your ESXI server
$ds=Get-DataStore -Name DatastoreNameGoesHere #Datastore you created at the start of the semester if you were able to, otherwise just use datastore1
$linkedclone = "awx"
#Create the tempory VM
$linkedvm = New-VM -LinkedClone -Name $linkedclone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
```
### Scripting, Validating, and Further Configuring your New VM

* Additionally, we were instructed to script this process using PowerCLI. I have a link to my script [here](https://github.com/fosamil0x/SEC-480-01/blob/main/vmsetup.ps1)

* To make sure it worked, open your vSphere client again on MGMT and you should see the new VM show up
<img width="337" height="429" alt="image" src="https://github.com/user-attachments/assets/4e795c62-d833-4b9a-b792-fbb850bd21a3" />

* We can check the Network Adapter by running `$linkedvm | Get-NetworkAdapter`. It's probably on VM Network. We want to change it to your 480 network using `$linkedvm | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName 480-internal` (if your network is called 480-internal)
<img width="783" height="445" alt="image" src="https://github.com/user-attachments/assets/2acdc80e-faa3-4e5d-a65e-2e344e62c3cd" />

* With the network adapter set properly, we can put the new awx VM in the prod folder we created earlier and power the VM on. 