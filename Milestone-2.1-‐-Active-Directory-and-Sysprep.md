# Active Directory
## Walkthrough
### Installing Win Srv 2019 for a Sysprepped AD
* Create a VM with 2cpu, 4GB of RAM, 90GB of storage, and on the VMNetwork. I named mine 480-dc1-luc.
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

* After installing all updates and installing VMware tools, use wget to pull [this script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1) to your machine. Run these commands line by line and be sure to keep an eye out for the commented lines because those are still useful. Remove the # from all but the 3rd line. Set a password ($pw) after the `$pw = Read-Host -AsSecureString` line is read. 
<img width="857" height="362" alt="image" src="https://github.com/user-attachments/assets/ea6ea3bd-2bd3-457e-a0fa-33c249b202f7" />

* After this script ran, the VM powered off. ** To avoid MAC Address problems later, I removed the Network Adapter from my VM and then added a new one. Click on the dropdown for the new adapter and ensure that the type is Automatic and the address is BLANK. ** Also at this point, you can change the CD/DVD drive to Host Device. After this, take a snapshot.
<img width="789" height="589" alt="image" src="https://github.com/user-attachments/assets/aee7961a-0016-4d8b-99c9-aa61505997b8" />

* Get SSH ready to go! After the snapshot is ready, put the machine on the 480 internal network and turn the box back on. It may prompt for a new password, which is fine. Set a password that you can remember. Then go to the box and set up networking with the following settings:
<img width="897" height="557" alt="image" src="https://github.com/user-attachments/assets/03f04d4e-65ff-43ba-897c-4d8fc2b34c7f" />

* Set your hostname using `Rename-Computer -NewName "480-dc1-luc" -Restart` in a powershell prompt.

* This may be frustrating, so if it is an issue, shut off your box, remove the adapter, and add a new one on 480-internal. Once your addresses are set, you can SSH to the Win Srv from your Xubuntu box using `ssh Administrator@10.0.17.2`. Trust the fingerprint and enter the password you set. At this point, you should be able to move forward from your mgmt box.
<img width="791" height="268" alt="image" src="https://github.com/user-attachments/assets/0d66adcd-5266-46d1-80d9-2b1dc7eb3b3c" />

### SSH from MGMT to your Windows Server for AD Setup
* Install ADDS, DNS, and create A and PTR records
* ADDS [I used this guide](https://medium.com/@serkanturan_79203/installing-active-directory-with-powershell-ea48de56088c)
1. Install ADDS Using `Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools`
2. Import a module for ADDS using `Import-Module ADDSDeployment`
3. **Be sure that your hostname is set on DC1, then install your forest `Install-ADDSForest -DomainName "yourname.local" -InstallDNS`
<img width="649" height="404" alt="image" src="https://github.com/user-attachments/assets/b1043881-7cbf-41ba-bba1-7d9fe268b9f5" />

<img width="652" height="451" alt="image" src="https://github.com/user-attachments/assets/097cbde5-dc40-4bcd-a463-7c6f1df10729" />

* It rebooted after this point, so my SSH connection ended.
* Verify that your stuff worked with the command `Get-Service adws,kdc,netlogon,dns` 
* Afterword, create a domain admin user
1. Set a password in a variable using `$password = ConvertTo-SecureString "YourStrongPassword" -AsPlainText -Force`
2. Create the user using `New-ADUser -SamAccountName "firstname-adm" -UserPrincipalName "firstname-adm@firstname.local" -Name "firstname-adm" -Enabled $true -AccountPassword $password -ChangePasswordAtLogon $false`
3. Add them to the Domain Admins group using `Add-ADGroupMember -Identity "Domain Admins" -Members "firstname-adm"`
* At this point, you should also be able to SSH to your Domain Admin account.

### SSH from MGMT to your Windows Server for DNS Setup
* Create DNS zone and records using the following commands
1. Create a DNS zone using `Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ReplicationScope "Forest" -DynamicUpdate "Secure"`. Also, add a DNS forwarder using `Add-DnsServerForwarder -IPAddress 8.8.8.8 -PassThru`
2. Create **A RECORDS** using `Add-DnsServerResourceRecordA -Name "HostnameOfDevice" -ZoneName "firstname.local" -IPv4Address "IP.Address.Of.Device"` #create an A record for all hosts but the dc
3. Create **PTR RECORDS** using `Add-DnsServerResourceRecordPtr -Name "<LastOctet>" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "hostname.firstname.local"`
* Do this for the following devices: vcenter at 10.0.17.3, 480-fw-yourname as 10.0.17.2, 480-mgmt-yourname at 10.0.17.100, 480-dc1-yourname (just PTR needs to be added) at 10.0.17.4
* To check records, use `Get-DnsServerResourceRecord -ZoneName "firstname.local"`
* PTR Records: 
<img width="651" height="214" alt="image" src="https://github.com/user-attachments/assets/ffabcbad-e51c-48bf-b9b2-e8614cc2d8af" />

* A Records (including `-RRType A` flag):
<img width="650" height="239" alt="image" src="https://github.com/user-attachments/assets/3026ebea-a958-4a70-b41d-a252b8d11ce2" />

* If you make a mistake and need to delete a record, here's how to do that in Powershell:

* **A RECORDS** `Remove-DnsServerResourceRecord -ZoneName "firstname.local" -RRType "A" -Name "Hostname" -Force`

* **PTR RECORDS** `Remove-DnsServerResourceRecord -ZoneName "17.0.10.in-addr.arpa" -RRType "PTR" -Name "last_octet" -Force`


### Enable RDP
1. Run `Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0`
2. Then run `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"`

### Install RDP Client on MGMT
* By default, some versions of Ubuntu used to have a program called Remmina. It isn't included anymore and it hasn't been updated in a while, but it does still work. Install it using the commands below:
1. Add a repository for the tool using `sudo apt-add-repository ppa:remmina-ppa-team/remmina-next`
2. Update things using `sudo apt update`
3. Install the tool and plugins using `sudo apt install remmina remmina-plugin-rdp remmina-plugin-secret`
4. Make sure it isn't running after you in stall it using `sudo killall remmina`
* At this point, the client should be installed. Navigate to the Ubuntu menu and search Remmina.
<img width="447" height="548" alt="image" src="https://github.com/user-attachments/assets/321aa4a7-49e1-4c4b-82de-352c14b3ddc4" />

* Open it and build a profile for RDP connections to your dc1 box.
<img width="821" height="531" alt="image" src="https://github.com/user-attachments/assets/44524c02-6b6a-422f-add7-b339e7df358e" />

* Select "Save and Connect" to open a connection. A window may ask to confirm that you want to connect, hit yes. After that, it should load a new window with the connection. 
<img width="972" height="601" alt="image" src="https://github.com/user-attachments/assets/b82f5461-9104-4efd-bd1f-d29fda06aa65" />

### SSH from MGMT to your Windows Server for DHCP Setup
1. Install DHCP using `Install-WindowsFeature -Name DHCP -IncludeManagementTools`. Verify that it installed using `Get-WindowsFeature -Name DHCP`
2. Create the DHCP Zone using `Add-DhcpServerv4Scope -Name "dhcpscope1" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 | Set-DhcpServerv4OptionValue -DnsServer "10.0.17.4" -Router 10.0.17.2 -DnsDomain "firstname.local"`
3. Add the DHCP server to the DC using `Add-DhcpServerInDC -DnsName firstname.local -IpAddress 10.0.17.2`
4. Restart the DHCP service `Restart-service dhcpserver`
5. Verify your work with `Get-DhcpServerv4Scope` and `Get-DhcpServerInDC`
* I created a test VM to make sure that this worked. I did the same steps as my mgmt vm to create a test vm. I left it on a DHCP address on the 480-internal network and it worked!
<img width="878" height="325" alt="image" src="https://github.com/user-attachments/assets/f2717ab6-b4b3-4237-a574-6d53abeb613b" />
<img width="987" height="546" alt="image" src="https://github.com/user-attachments/assets/edcdd67d-4ad3-4a28-a92b-c06ce23498e9" />

### Verification Commands
* Verify Domain: `Get-ADDomain`
* Verify services: `Get-Service adws,kdc,netlogon,dns`
* Verify DNS A Records: `Get-DnsServerResourceRecord -ZoneName "firstname.local" -RRType A`
* Verify DNS PTR Records: `Get-DnsServerResourceRecord -ZoneName "17.0.10.in-addr.arpa" -RRType PTR`
* Verify DHCP Scope: `Get-DhcpServerv4Scope`
* Verify DHCP Server running on DC1: `Get-DhcpServerInDC`
