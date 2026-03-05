# Milestone 6 - Blue Network and vyos Provisioning with Ansible
## Reflection
### New Functions
* new-network | This function lets a user create a new switch and portgroup with a user-defined name. It reads a config file for default info.
* get-ip | This function gets the IP address, MAC address, VM Name, network name, and network adapter name for each interface of a VM. 
* startvm-stopvm | This function lets you start or stop a given VM. 
* set-net | This function lets you set the network adapter of a given VM to a provided network.

### Removing a Virtual Switch
<img width="970" height="129" alt="image" src="https://github.com/user-attachments/assets/ee9967af-8865-446d-981d-fc100bd4fdf6" />

* This command may be helpful if you are testing switches with random names that you don't need to keep. 

### Ansible Ping
* I wrote an file for my fw-blue7 called fw-blue7-vars.txt which I used as an inventory file. This file contained some info about my fw-blue7-luc VM that I created during this lab. The file is available on the main page of my github for reference. With that set up, I ran an ansible ping command in a Bash terminal which returned the output required for this lab!

<img width="1152" height="322" alt="image" src="https://github.com/user-attachments/assets/e13b08e9-6f53-4a7f-8092-c9a415d7dc55" />

### Vyos Provisioning
* Vyos Inventory File: https://github.com/fosamil0x/SEC-480-01/blob/main/ansible/inventories/fw-blue7-vars.txt
* Vyos Playbook: https://github.com/fosamil0x/SEC-480-01/blob/main/ansible/vyos-config.yml
* Vyos /config/config.boot file: https://github.com/fosamil0x/SEC-480-01/blob/main/ansible/files/vyos/config.boot.j2

* These files above (in the correct directories) allowed me to carry out a provisioning process with Ansible! Essentially, this process interacts with the current IP of fw-blue7-luc and the variables defined in that inventory file to set interfaces and services up at a base level. This base level is defined by the config file, which also sets a hostname and sets a HASHED password for the vyos user. 

* NOTE: WATCH YOUR SYNTAX! If even one character is missing or in the wrong place, it is highly likely that things will fail. Make sure you use dashes where they should be, avoid using tab to create files, and check your spelling often. I tried using tons of googling to help figure out what my problems were, but it turns out the best thing was just reviewing my syntax. One command that was really useful was `compare saved` which I ran from my VYOS box after I tried importing my config but it wouldn't apply the changes. This helped me find a few of my syntax errors. After fixing those, everything worked as it was supposed to!