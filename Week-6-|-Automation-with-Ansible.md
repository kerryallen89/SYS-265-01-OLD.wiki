## Automation with Ansible

Systems Administration 1 featured a very short introduction to Automation of Linux Administration using Ansible.  We will extend this in Systems Administration 2, to include more advanced topics as well as the inclusion of Windows.  We will control our heterogeneous server environment using Ansible on Ubuntu.

Please Power down and say goodbye to web, nmon, and docker.  These systems will be deleted by tomorrow to make room for several new VMs. You keep ad01, fw01, mgmt01 and wks01. 

## SETTING UP CONTROLLER-KERRY VM:

![image](https://github.com/user-attachments/assets/0c76198d-2228-4c7c-974a-416788856ae1)

**MAKE SURE ITS ON LAN**

````
cd /etc/netplan

nano 00-installer-config.yaml
````
![image](https://github.com/user-attachments/assets/86012810-3239-41c3-ba40-85983fa5d984)

![image](https://github.com/user-attachments/assets/db0f858e-0271-4ebe-a3b6-c06be0fb5242)

**To change hostname:**
````
sudo nano /etc/hostname
````
![image](https://github.com/user-attachments/assets/b311eab2-4eb3-42c3-a5b9-16ee54389b3e)

**Adding the user 'kerry'**

![image](https://github.com/user-attachments/assets/880aa4dd-b493-4d8a-ba96-5f168fc9e761)

![image](https://github.com/user-attachments/assets/1e2fb363-afa1-4f47-90c1-48ffce83080c)

![image](https://github.com/user-attachments/assets/4ab93331-8102-4985-b405-3b00514d3da4)

**Adding the user 'deployer'**

![image](https://github.com/user-attachments/assets/1f2441e1-f1b7-458c-9b88-a15f2a1b2b8f)

![image](https://github.com/user-attachments/assets/d27de0b4-7f55-41f0-a350-e9b0418c62b1)

**Using cloud.cfg to save the new hostname:**

![image](https://github.com/user-attachments/assets/9e1d82da-a8d8-4cbd-a082-fd2f6eb003d4)

![image](https://github.com/user-attachments/assets/d3efa219-819f-42fd-82fe-580a4ab104cf)

**To fix this error, do this (MUST BE DONE FOR BOTH KERRY AND DEPLOYER)**

![image](https://github.com/user-attachments/assets/9e402682-0342-4783-89b5-8e6b31dd5d79)

![image](https://github.com/user-attachments/assets/f0edbf60-f93a-4c5a-903c-f58691961197)

**Now moving on to finishing setting up the hostname**

````
su - deployer / kerry 

sudo nano /etc/cloud/cloud.cfg
````

![image](https://github.com/user-attachments/assets/d440ad67-a9c2-44a1-8763-a808ff2b83d9)

````
sudo reboot
````
## DISABLING SSH ROOT LOGIN:

````
nano /etc/ssh/sshd_config

sudo service ssh restart

sudo service ssh start
````
![image](https://github.com/user-attachments/assets/97f7fc3e-c6da-4761-a2ca-b553d14cfd10)

![image](https://github.com/user-attachments/assets/ac4ff496-03a3-457c-b4d4-83d90c245dee)

![image](https://github.com/user-attachments/assets/8c5a51ce-e3cc-4546-b2f3-1d645f9f6971)

### ADDING CONTROLLER-KERRY VM TO THE DNS IN MGMT01-KERRY

![image](https://github.com/user-attachments/assets/c672caa2-a146-47b1-9ad8-d48ae4fbce98)

![image](https://github.com/user-attachments/assets/ae2bf357-96e4-4e6f-a071-14dec2a63eb8)

![image](https://github.com/user-attachments/assets/36b20c82-21f9-46ab-8c26-a0eae565d9b3)

## SETTING UP ANSIBLE01-KERRY:

![image](https://github.com/user-attachments/assets/354f5666-f29e-4d9c-ae21-baac69c9c51b)

**MAKE SURE ITS ON LAN** 

![image](https://github.com/user-attachments/assets/af35e95d-bac3-4b51-9715-26b51e519747)

![image](https://github.com/user-attachments/assets/758db8de-35f1-45fa-8202-a3a2dcc16902)

**Restart network by running 'systemctl restart NetworkManager'**

![image](https://github.com/user-attachments/assets/d5fbf437-4637-4bda-b70b-c96eb88ba1a5)

**Adding deployer as a sudo user**

````
useradd deployer

passwd deployer

usermod -aG wheel deployer
````
![image](https://github.com/user-attachments/assets/07bf0c14-9a05-47f5-8669-a47516337507)

![image](https://github.com/user-attachments/assets/ca5cd72a-011a-4d94-b8a5-5d975ed4724b)

### Disabling root ssh inside Ansible01-kerry

````
sudo -i

nano /etc/ssh/sshd_config

systemctl restart sshd

systemctl start sshd
````

![image](https://github.com/user-attachments/assets/67183d75-f231-4967-b3be-1d9089cde004)

### Adding ansible01-kerry to the DNS server inside Mgmt01 VM

![image](https://github.com/user-attachments/assets/30a6f848-dfea-46e2-b366-831d64e93a35)

![image](https://github.com/user-attachments/assets/78829dbe-2f94-4f72-a87c-a4f1b367d7d5)

![image](https://github.com/user-attachments/assets/6a00d0c8-1a3f-4319-b849-6e1eac87a870)

## SETTING UP ANSIBLE02-KERRY:

![image](https://github.com/user-attachments/assets/93e96028-7029-4386-8905-163e8c5732c1)

**MAKE SURE ITS ON LAN**

![image](https://github.com/user-attachments/assets/a5f7e283-7c1f-403a-b6b8-47058e0762c6)

![image](https://github.com/user-attachments/assets/1ebc51d7-8879-4af3-947e-47279e35c519)

**Restart network manager**

````
systemctl restart NetworkManager

systemctl status NetworkManager
````

![image](https://github.com/user-attachments/assets/f6ba1077-90cd-4d87-9f4c-12515530f2c0)

### **Adding deployer as a sudo user**

````
useradd deployer

passwd deployer

usermod -aG wheel deployer
````
![image](https://github.com/user-attachments/assets/e2f30c0b-2f38-45ba-8e80-e1cf9dd135ac)

![image](https://github.com/user-attachments/assets/2209e271-87c7-486b-9775-b4f17d117d0f)

### Disabling root ssh inside Ansible02-kerry

````
sudo -i

nano /etc/ssh/sshd_config

systemctl restart sshd

systemctl start sshd
````

![image](https://github.com/user-attachments/assets/1b8c5c5a-477f-4497-b63a-e1186ff427da)

### Adding ansible02-kerry to the DNS server inside Mgmt01 VM

![image](https://github.com/user-attachments/assets/ca841a88-1fea-44e9-a070-cf126094e323)

![image](https://github.com/user-attachments/assets/aed6798b-8db8-4b07-b7cd-e4284b8ef705)

![image](https://github.com/user-attachments/assets/b0c0f416-894a-45e0-8054-04fb93535da3)

## Deliverable 1.  A screenshot similar to the one below showing an SSH session from mgmt01 to controller and within that session a DNS lookup for controller against ad01, pinging ansible1, ansible2 and champlain.edu

![image](https://github.com/user-attachments/assets/08c7aeda-fbca-4800-9822-21afeb110bf6)

## Deliverable 2.  Within your ssh login as a named sudo user, use sudo su - deployer to switch to the deployer user.  Provide a screenshot similar to the one below.

![image](https://github.com/user-attachments/assets/b319a2cf-f794-4fa5-b0ee-e52d73d9ea6c)

## Installing Ansible

````
sudo apt install ansible sshpass python3-paramiko
````
**NOTE: Stay inside root@controller-kerry**

## Deliverable 3.  Provide a screenshot similar to the one below, indicating a successful ansible installation:

![image](https://github.com/user-attachments/assets/3598d54d-f7b5-471e-84e3-c3ddfb928524)

## Create /etc/sudoers.d/sys265 on all Linux systems.

Although it is not uncommon to update /etc/sudoers directly, it is far easier to script the addition of a file to /etc/sudoers.d.  The following line allows the deployer sudo user to elevate without a password.

**For Controller:**

![image](https://github.com/user-attachments/assets/f99597b5-4f73-43a8-b357-8cb30732d65d)

**For ansible01:**

![image](https://github.com/user-attachments/assets/e617c4e5-c4e5-4625-b7d3-944ea1a14026)

**For ansible02:**

![image](https://github.com/user-attachments/assets/61981525-647a-44ab-9da7-47a6d00e01fc)

As the deployer user on controller, create an RSA keypair with a passphrase protected private key and using ssh-copy-id, add deployer@controller's public key to the deployer accounts on ansible1 and ansible2.

````
ssh-keygen -t rsa -C "sys265"

ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible01-kerry

ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible02-kerry
````

![image](https://github.com/user-attachments/assets/66427fdd-ac8a-4757-ae3b-eddaa9322677)

![image](https://github.com/user-attachments/assets/d2fed660-e11e-4bf3-907a-494ce1572690)

![image](https://github.com/user-attachments/assets/b0c1d32d-a60f-4ea7-941e-c3a8fc589bd5)

**ssh-agent allows for you to decrypt your private key for about four hours. This allows you to only have to type your passphrase once every four hours. The eval command tests to see if ssh-agent is running, and if it isn't, it will then run it.**

![image](https://github.com/user-attachments/assets/e799e9be-274e-4b3e-ada0-589a35a6d065)

## Deliverable 4.  Demonstrate passwordless ssh with rsa authentication to both ansible1 and ansible2 from the controller.  Provide a screenshot similar to the one below that shows passwordless authentication and then passwordless elevation to root on each system.

![image](https://github.com/user-attachments/assets/e2b738d3-3f57-48bc-acb0-89891d456e93)

## First run

Setup the following directory hierarchy and inventory file on controller-yourname.  The assumption is that ansible1-yourname and ansible2-yourname resolve via DNS.  Run the first ansible ping.  

![image](https://github.com/user-attachments/assets/30ec5a3a-d21e-414e-a0c1-f6ea1499d848)

![image](https://github.com/user-attachments/assets/bbf2d4bd-f4e7-4651-bd99-71ecff68360a)

**Try a few ad-hoc operating system commands similar to the use of id below.**

![image](https://github.com/user-attachments/assets/dbd0e690-931b-4fae-bc15-bfbd0dca0d93)

## Deliverable 5.  Provide a screenshot of one of your executed commands (not id)

````
ansible all -a "free -m" -i inventory.txt
````
![image](https://github.com/user-attachments/assets/5520ee52-f1e9-4bc6-ae29-c5f004682840)

NOTE: Credit to Lily Pouliot's [github](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/wiki/Lab%E2%80%9006#deliverable-5--provide-a-screenshot-of-one-of-your-executed-commands-not-id) for this command. The **-a "free -m"** command shows how much memory each VM has, it also shows how much is used up and what's available. 

## Updating your inventory

Update your inventory to categorize your ansible2 host by type.  Then test ping against just the hosts under the [webmin] tag

![image](https://github.com/user-attachments/assets/6b2ed30c-b9a3-4070-be10-4b99e4034b75)

````
ansible webmin -m ping -i inventory.txt
````

![image](https://github.com/user-attachments/assets/f93ad10b-c3c3-4fe0-9a0b-acc56e0497cb)

## webmin playbook installation

Ansible Galaxy is similar to Docker Hub, and contains a rich set of Ansible scripts.  We are going to use a relatively simple script that installs an administration tool on Rocky server.

![image](https://github.com/user-attachments/assets/233b8918-a3c8-4514-b23a-e417ba01775e)

Configure the inventory so that ansible2 is in the webmin group.  Create a playbook called webmin.yml within the roles directory that has the displayed content. Don't use tabs, use two spaces for indentation. 

![image](https://github.com/user-attachments/assets/614fdbd0-8c5f-4586-8fda-40cd6d8830f3)

## Execute the playbook (may take a moment):

````
cd ..

ansible-playbook -i inventory.txt roles/webmin.yml
````

### **Troubleshooting w/ Ansible Playbook**

**Got this error when trying to use the ansible playbook. To fix, I had to install Webmin. The instructions can be found [here:](https://www.digitalocean.com/community/tutorials/how-to-install-webmin-on-debian-10) (Credit to Lily Pouliot once again)**

**Unfortunately that didn't work 😢, prob because it was for Debian 10 and not Rocky. As Lily's solution helped me so far, I will be also doing this on Ansible02-kerry instead of Controller just for simplicity.**

![image](https://github.com/user-attachments/assets/9763f0c6-9d4e-4264-bc1f-1621cd3ad257)

**The guide Lilly used is [here:](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-webmin-on-centos-7)**

![image](https://github.com/user-attachments/assets/36e49666-43f8-4a88-ae0f-b47934424226)

![image](https://github.com/user-attachments/assets/be815a21-f1c1-490f-96fb-10ea75048ef5)

### **IT WORKED LETS GOOOOOOOOOOOOOOO**

![image](https://github.com/user-attachments/assets/36ab075a-12c4-4db9-9e53-d1f19ddb9f4c)

**It took me a bit to get the website to load**
* All I had to do was restart the playbook while loading into the website which is weird but it worked
* For the login details, use root and the champlain password

![image](https://github.com/user-attachments/assets/03a557a8-9cc2-484d-a5a1-45b05d62361e)

## Deliverable 6.  Provide a screenshot that shows some aspect of Webmin's logged-in interface like the one shown below:

![image](https://github.com/user-attachments/assets/9b97df44-5d04-4057-9969-a92ca3f5c3ae)

## Ansible Galaxy

Head over to galaxy.ansible.com and spend some time looking for roles that are built for CentOS, Redhat or EL version 7.

**I saw this portion was optional so I didn't do it, but it would be pretty cool to do this as a future project!**

### For this portion, get rid of ansible02-kerry as the next deliverable will be for ansible01-kerry

````
cd ansible

nano inventory.tst
````

![image](https://github.com/user-attachments/assets/4faeb65a-65a6-43d3-809a-dca89fe225d5)

I then added a new port 80 to the ansible01-kerry firewall

````
sudo firewall-cmd --permanent --add-port=80/tcp

sudo firewall-cmd --reload

sudo firewall-cmd --query-port=80/tcp
````

![image](https://github.com/user-attachments/assets/92a96131-7f72-47e6-9422-ba45b9e1a445)

### If you download this role, it will create a simple apache server. The website for Ansible Galaxy can be found [here:](https://galaxy.ansible.com/ui/standalone/roles/allanroque/deploy_apache_server/documentation/)

* Once again credit to Lily Pouliot for the guide on how to download Ansible Galaxy, shes the goat. But basically the rundown for this is that this role will provide a straightfoward Apache web server installation, which is perfect for testing and demo purposes. Its specifically designed to be straightfoward and simple to allow enabliong quick deployment of an Apache enviornment that is fit for devlopment, demos, or educational use. 

````
cd ansible/roles
ansible-galaxy role install allanroque.deploy_apache_server
````

![image](https://github.com/user-attachments/assets/b5b7750b-8b69-4370-859a-9dc591a3004d)

### Create a new yml file that is called apache.yml in the roles directory

````
cd roles
nano apache.yml
````

![image](https://github.com/user-attachments/assets/3e98648d-05ff-45c0-863f-386bc0710e67)

````
cd ..

ansible-playbook -i inventory.txt roles/apache.yml
````
## Deliverable 7:  Deploy a different role to ansible1.  Provide a screenshot of your successful playbook execution

![image](https://github.com/user-attachments/assets/b24ed105-2827-4b3e-868c-66a86b920e78)

## Deliverable 8:  Provide a screenshot of your new service functionality from a remote client perspective.

![image](https://github.com/user-attachments/assets/48ddd2a8-3c83-45a6-b8e5-cfad61b6b89c)

**This shows the version of Apache im running**

![image](https://github.com/user-attachments/assets/8f993d7d-1f7e-44de-a438-ca68db680d46)

## Preparing MGMT01 for Ansible

Beginning in Spring of 2021, we start using SSH services on Windows Systems in lieu of WinRM, so these instructions may be different from ones you have seen before.  OpenSSH may have been pre-installed on MGMT01 and on WKS01, but is not typically default. 

If installing it becomes funky (i.e. looks like it can install, but actually doesn’t), then there are 2 usual options: a) it's possible the Windows Update service needs to be Automatically enabled and host restarted, or b) navigate through OpenSSH’s Github to select + install the correct .msi installer file, which bypasses Windows Update Services enablement.

### Start Windows Update Service
* Open the **Services** application as an administrator
* Go to **Windows Update**
*Change from disabled to **Automatic**

![image](https://github.com/user-attachments/assets/ae054969-cf19-4bc6-a454-543563d27781)

### Make sure OpenSSH is running on mgmt01

![image](https://github.com/user-attachments/assets/a091d906-9596-461f-86b6-7d7d912d1585)

![image](https://github.com/user-attachments/assets/9047ec75-c568-4875-91c8-fe1abefbdcaa)

**Since I don't see it in Services, I must install it. To do this, go into a administrator powershell prompt and enter the following:**

````
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

Start-Service sshd

Set-Service -Name sshd -StartupType 'Automatic'
````

### Set PowerShell to be Default Shell for SSH

````
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
````
![image](https://github.com/user-attachments/assets/e9461f9d-6c36-462e-af3f-224232720aaf)


## Troubleshooting OpenSSH

Why wouldn't there be issues yah know ☹️ 

Unfortunately when trying to do "add-windowscapability" I was unable to do so as the service couldn't be started. It said it was due to it being disabled or because it has no enabled devices associated with it. I couldn't get rid of it despite trying these solutions below:

* [Installing and Enabling OpenSSH on Windows](https://docs.ssw.splashtop.com/docs/installing-and-enabling-openssh-on-windows)
* [Get Started with OpenSSH for Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=gui)

![image](https://github.com/user-attachments/assets/db8546f7-d008-4300-8b90-b4cdea1c481f)


### Troubleshooting, yay....

* The ssh froze a bunch and I finally got one that straight up suspended itself after a couple of minutes.

![image](https://github.com/user-attachments/assets/2f98333f-eabc-494a-8fb6-bf19869471f0)

* **THE FOLLOWING SOLUTION IS FROM [SAVANNAH CIAK](https://github.com/savannahc502/SavC-TechJournal-SYS265/wiki/Deep-Dive-into-Ansible-%26-SSH%3A-Part-2-on-Windows#troubleshooting-openssh-installation), UNFORTUNATELY DIDN'T WORK. THE NEXT SOLUTION BELOW THIS IS FROM HANNALORE SANOKKLIS**

![image](https://github.com/user-attachments/assets/56161ddf-d0f9-4649-8fb1-2710f83ee6d4)

![image](https://github.com/user-attachments/assets/208d2a1a-c181-477c-b81d-793793500588)

Download the latest release from https://github.com/PowerShell/Win32-OpenSSH/releases, then perform the following commands in an ADMINSTRATOR POWERSHELL INSTANCE:

````
PS C:\Windows\system32> Unblock-File C:\Users\kerry.allen-adm\Downloads\OpenSSH-Win64.zip

PS C:\Windows\system32> Expand-Archive C:\Users\kerry.allen-adm\Downloads\OpenSSH-Win64.zip -DestinationPath .

PS C:\Windows\system32> Copy-Item -Recurse C:\Users\kerry.allen-adm\Downloads\OpenSSH-Win64\ 'C:\'

PS C:\Windows\system32> &icacls C:\OpenSSH-Win64\libcrypto.dll /grant Everyone:RX

````
**Then run the install-sshd.ps1 from the folder:**

![image](https://github.com/user-attachments/assets/f2c1d4bb-9cfd-4d7c-9351-00b3859e53e5)

**Set the startup to automatic with the follwing commands:**
````
PS C:\Windows\system32> &sc.exe config sshd start= auto

PS C:\Windows\system32> &sc.exe config ssh-agent start= auto
````
**Start the OpenSSH Authentication Agent and SSH Server services with these commands:**
````
PS C:\Windows\system32> &sc.exe start sshd

PS C:\Windows\system32> &sc.exe start ssh-agent
````
Finally, open port 22/tcp on the firewall:

````
netsh advfirewall firewall add rule name="Open Port 22" dir=in action=allow protocol=TCP localport=22
````

## Set Powershell to be the Default Shell for SSH

If you get a normal command prompt when logging in over SSH, Run the following 2 commands to change the ssh shell to powershell (*Could Copy/Paste this, instead of typing)

````
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
````

![image](https://github.com/user-attachments/assets/5be329d6-b5d8-4ead-bea5-bdb2dcb22d64)

### Troubleshooting, yay....

Why wouldn't there be more issues ☹️ 
* My login credentials for kerry.allen-adm@kerry.local@mgmt01-kerry aren't working, either they don't exist or if I ever made them I am putting the wrong password in.

![image](https://github.com/user-attachments/assets/31f3983e-bd2f-4e48-aede-8a1fcacb6491)

**To fix this, I followed commands from [Hannahlore Sanokklis's](https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/Automation-with-Ansible-Lab#windows-automation) Github about this as she was having the same issue:**

* `net stop sshd`
* `net start sshd`
* `New-LocalUser -Name 'whatever you want' -NoPassword`

![image](https://github.com/user-attachments/assets/f9d04079-5f48-4ec9-8864-d9603093574d)

**view/change sshd file**
* `notepad %programdata%\ssh\sshd_config`
* Use "run" and search for "%programdata%", then open ssh -> sshd_config with notepad if the command above doesn't work

**Uninstall client/server**

* in Settings --> Manage Optional Features, then uninstall the client and server

![image](https://github.com/user-attachments/assets/5430d351-b134-47c0-af0b-cc4e5bb66516)

**Reinstall with different method**

* Download `OpenSSH-Win64` zip (https://github.com/PowerShell/Win32-OpenSSH/releases)
````
Unblock-File C:\User\kerry.allen-adm\Downloads\OpenSSH-Win64.zip

Expand-Archive C:\User\kerry.allen-adm\Downloads\OpenSSH-Win64.zip -DestinationPath .

Copy-Item -Recurse .\OpenSSH-Win64\ 'C:\'

&icacls C:\OpenSSH-Win64\libcrypto.dll /grant Everyone:RX

C:\OpenSSH-Win64\install-sshd.ps1
````

![image](https://github.com/user-attachments/assets/69a2815b-8a3e-4ff4-ad72-ecde555c2f2d)

````
&sc.exe config sshd start=auto

&sc.exe config ssh-agent start=auto

&sc.exe start sshd
````

![image](https://github.com/user-attachments/assets/bf40ce82-4439-42e4-b262-5fedf67513e0)

**Make sure Windows Defender's Firewall is open for Port 22**

* `New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH SSH Server' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22 -Program "C:\OpenSSH\sshd.exe"`

![image](https://github.com/user-attachments/assets/a7d28dee-d829-4551-a728-f0fd8d943960)

**To make sure PowerShell is the default to ssh, I used this command below**

![image](https://github.com/user-attachments/assets/75dfcbb5-1c1c-4738-8eb3-6bd6b0c924ee)

**Make sure to reboot windows**
* `shutdown /t 0 /r`

### I FINALLY GOT OH MY GOD!

![image](https://github.com/user-attachments/assets/126e07f4-c939-4165-becd-f92ec23639c7)

I DONT KNOW HOW IT WORKED BUT IT DID! I TRIED THIS YESTERDAY BUT IT DIDN'T WORK NOW IT DID!!!!!!!!

## Deliverable 9.  Provide a screenshot that shows a successful ssh login to a powershell prompt from controller to mgmt01 similar to the one below.

![image](https://github.com/user-attachments/assets/6799cc7e-8c48-4e24-8b4a-9fe5a46a4676)

## Update Inventory File with new group

Update your inventory file to add a new group called windows with mgmt01-yourname as the host in that group.  Also include the variables associated with that group [windows:vars].

![image](https://github.com/user-attachments/assets/2ad14dcb-ca58-47c6-b80d-bd7414c7f8f7)

## Deliverable 10.  Provide a screenshot similar to the one below that shows a successful win_ping from controller to mgmt01.

![image](https://github.com/user-attachments/assets/a11cc0d8-afed-46c7-af1d-bc79d44208ad)

Add wks1 to your inventory under the windows category and rerun the win_ping.  You will likely get the following common error:

![image](https://github.com/user-attachments/assets/584c0b84-1b55-497a-a415-ff04b9d8a197)

### Adding SSH Service on Windows inside of WKS01

````
Unblock-File C:\Users\kerry.allen-adm\Downloads\OpenSSH-Win64.zip

Expand-Archive C:\Users\kerry.allen-adm\Downloads\OpenSSH-Win64.zip -DestinationPath .

Copy-Item -Recurse .\OpenSSH-Win64\ 'C:\'

&icacls C:\OpenSSH-Win64\libcrypto.dll /grant Everyone:RX C:\OpenSSH-Win64\install-sshd.ps1
````

**To fix script execution issues, do this (Not recommended if you don't know the risks):**

![image](https://github.com/user-attachments/assets/b21b8abb-e2d3-4f45-88bf-57e4c04e96dc)

![image](https://github.com/user-attachments/assets/9865c126-a066-4f3b-9151-5bd6d0f66c46)

![image](https://github.com/user-attachments/assets/2a42fcea-a085-421e-a3ff-32f9b153a348)

**Make sure Windows Defender Firewall is open for Port 22!**

````
New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH SSH Server' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22 -Program "C:\OpenSSH\sshd.exe"
````

![image](https://github.com/user-attachments/assets/0836079e-42db-47d5-a4d3-432d49fb3855)

**Set PowerShell to be defautl for SSH**

````
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
````

![image](https://github.com/user-attachments/assets/c3e960ad-ed5e-4512-8065-c2974cc9818c)

![image](https://github.com/user-attachments/assets/9013a967-45c5-4695-a110-32bb24f30860)

### Unfortunately, this is as far as I can go. I tried everything that I could do and nothing works. 

![image](https://github.com/user-attachments/assets/dfc4c36e-4e8d-40f0-95de-51399d9431de)



