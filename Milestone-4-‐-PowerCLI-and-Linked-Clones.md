# PowerCLI and Linked Clones
## Walkthrough
### Installing Dependinces
* The following commands allowed me to prep my box for this lab:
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
* Connect to your vCenter Server over Powershell. In a Powershell window, define your server as a variable using `$vcenter=vcenter.firstname.local` and connect using `
