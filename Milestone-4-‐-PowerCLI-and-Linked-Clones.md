# PowerCLI and Linked Clones
## Walkthrough
### Installing Dependinces
* The following commands allowed me to prep my box for this lab:
```
sudo apt install sshpass python3-paramiko git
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
* Lastly, install powershell using `sudo snap install powershell --classic` and run it using `pwsh`
<img width="664" height="383" alt="image" src="https://github.com/user-attachments/assets/58b074e5-6538-40ee-b010-a6efbfc923bb" />