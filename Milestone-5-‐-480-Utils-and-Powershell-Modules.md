# Milestone 5 - 480 Utils and Powershell Modules
## Walkthrough
### VsCode and Git
* In Powershell on your MGMT box, run `sudo snap install code --classic` to get VsCode. 
<img width="680" height="122" alt="image" src="https://github.com/user-attachments/assets/87c43ce3-a144-4d6f-9e10-62d8daf1afe3" />

* Exit Powershell and follow [these instructions](https://docs.google.com/document/d/1oMeSLm92TufumqtUFQPptNHtah5ZLTY5THYkM6tr12k/edit?usp=sharing) to get Git up and running. Use common sense, do not fill out your instructions with Furkan's information. Credit for this guide goes to Furkan from when I took SYS 320.

### Directories and Making a Module
* After getting Git, make a directory in your tech journal called modules, and then a directory in modules called 480-utils. Then run the following command to create a new module manifest.
<img width="894" height="279" alt="image" src="https://github.com/user-attachments/assets/a105ba04-7045-4ec8-8960-795d7047eb97" />

* Then create an empty file called 480-utils.psm1
<img width="622" height="57" alt="image" src="https://github.com/user-attachments/assets/063dcbaf-b548-4d05-a5e5-e44fbdf972cf" />

* With the file made, exit powershell and then exit root. Then go back to your tech journal's directory and type `code .` to open VsCode in your current directory
<img width="716" height="255" alt="image" src="https://github.com/user-attachments/assets/ab94e746-477d-4824-9826-42f28ca320da" />

# Starting your Module
* In VsCode, open your 480-utils.psm1 file
<img width="889" height="261" alt="image" src="https://github.com/user-attachments/assets/432659ce-23ac-45c1-bba2-ac18ec259921" />

* Add a quick banner function and then open the terminal using View > Terminal
<img width="913" height="522" alt="image" src="https://github.com/user-attachments/assets/e1ec8eec-415e-444b-8a3a-deb5e0a4e923" />

* In that powershell terminal, use `cd ./modules/` to switch to your modules directory. Change the path that is being used by running `code $profile` and hit open on the popup. 
<img width="964" height="615" alt="image" src="https://github.com/user-attachments/assets/d0b44b03-47e1-48c4-bac3-f2379b4cbf33" />

* Enter the code below to modify your path, which will set VsCode to use your current path as the proper directory. Make sure there's no extra slashes.
<img width="783" height="463" alt="image" src="https://github.com/user-attachments/assets/c140b7f3-d690-4759-b8e8-1a74d8f8f0c4" />

* Save that file, Then close and reopen VsCode. In your newly opened window, run `$env:PSModulePath` and it should return something like this:
<img width="807" height="150" alt="image" src="https://github.com/user-attachments/assets/44e82c1c-4249-41e9-ba8d-973f3d748576" />

* From here, run `Import-Module '/home/luc-480/Desktop/SEC-480-01/480-utils/480-utils.psm1' -Force`. This should only take a second.
<img width="916" height="123" alt="image" src="https://github.com/user-attachments/assets/494844e1-509c-49c9-a7a3-e092264060d3" />

* I then made a new function for connection to my server. The screenshot below shows it:<img width="1666" height="902" alt="image" src="https://github.com/user-attachments/assets/091c6956-5fe3-4dce-ad56-954f7ff27127" />

* I also had to run a command to import the PowerCLI module in VsCode. I ran `Install-Module -name VMware.PowerCLI -Scope CurrentUser` to get that set up. I then entered "y" and let it install. I then imported my script again with the `Import-Module` command again and then ran my function using `480connect -server "vcenter.luc.local". This prompted for my credentials! After connecting, I ran it again and it provided the message I wrote saying that it was already connected. 
<img width="2200" height="554" alt="image" src="https://github.com/user-attachments/assets/dc3ceca6-e998-46d9-bdf8-0f39c14116b0" />

* At this point, it's not worth me writing an entire wiki to explain my script. However, the content of my scripts is all available here:
[My 480 homepage](https://github.com/fosamil0x/SEC-480-01). Click through my .json, .psm1, driver, and .psd to get a sense of what I was doing for the remainder of the lab. 
