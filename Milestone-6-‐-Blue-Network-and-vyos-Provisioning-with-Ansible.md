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

