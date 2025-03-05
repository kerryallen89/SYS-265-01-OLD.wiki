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
ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible02-lily
````

![image](https://github.com/user-attachments/assets/66427fdd-ac8a-4757-ae3b-eddaa9322677)
