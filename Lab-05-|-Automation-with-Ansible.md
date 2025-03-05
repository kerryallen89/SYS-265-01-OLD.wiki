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

 

