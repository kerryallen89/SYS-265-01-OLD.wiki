## Docker01 Setup

![image](https://github.com/user-attachments/assets/47305f4d-bdf4-4211-91b6-fbfa013e0961)

* Make sure VM is on WAN
* IP Address: 10.0.5.12
* Hostname: docker01-kerry

This may prove more interesting than first expected, since your docker system is running Ubuntu 20.04 cloud server.  

Since docker01 doesn't have `nmtui` installed, we cannot access the GUI to update the network configurations, so we must do it manually.

You will need to figure out how to use:
* netplan to configure a static IP address using /etc/neplan/00-installer-config.yaml
* update cloud.cfg to save the new hostname
* manually update the hostname
* the hosts file

Network system, DNS records, hostname, domain suffix, named sudo user, & disable remote root SSH … just via Ubuntu and not CentOS. 

Note: Ubuntu has different groups for admins than CentOS. (Hint: use the id command as champuser to figure out what groups your named admin should be in)

**Change directory to /etc/netplan**

![image](https://github.com/user-attachments/assets/f78405a8-988a-4ebf-9156-82270cfbba39)

**Edit the file 00-installer-config.yaml using nano**
> use sudo otherwise it will not write

![image](https://github.com/user-attachments/assets/31382c5d-58e5-47ca-b724-4a89b0461b30)

**This adds the IP address, default gateway, and DNS server**

![image](https://github.com/user-attachments/assets/16aa4a9c-ae22-499c-94fc-5a68d70cad51)

**To apply the netplan, use the command below after successfully writing out the file**

![image](https://github.com/user-attachments/assets/9cac7083-61c7-4cd0-986d-8043e6d9e072)

**To chnage the hostname, nano into /etc/hostname**

![image](https://github.com/user-attachments/assets/7d5e9c55-627b-4db2-93df-2f72deacdccc)

as of now, it will display only `ubuntu` but change that to docker01-kerry

![image](https://github.com/user-attachments/assets/1f8211a1-56a0-47dd-af36-6b7b00eda9eb)

## To add a sudo user, `adduser` will be used instead of `useradd`. This allows for a home directory to be established:

![image](https://github.com/user-attachments/assets/c483b65d-a9df-4738-ac49-568bd89e8125)

![image](https://github.com/user-attachments/assets/b1e4fb07-44d8-4bcb-bfd9-405b7db7763f)

**To check what groups the user is in, run it with the `id` command**

![image](https://github.com/user-attachments/assets/e59d6690-31c1-4c98-ade4-41f9912b2f56)

**To add the user to the administrator group, we must use the command `usermod`**

![image](https://github.com/user-attachments/assets/fee6ef82-eae9-49fd-bd4a-de5719d69062)

**We can use the `su` command to switch to the new user account**

![image](https://github.com/user-attachments/assets/a2fd2995-2e2e-41f3-afe7-5afb545790f1)

### Update cloud.cfg to save the new hostname
* Open cloud.cfg file using `sudo nano /etc/cloud/cloud.cfg`
* Set prserve_hostname to true
* Save file and reboot using `sudo reboot`

![image](https://github.com/user-attachments/assets/925662df-1a15-4d32-b231-981c4d879898)

![image](https://github.com/user-attachments/assets/3818b939-d3b7-4876-996c-3932955c0ff1)

## Disabling the SSH Root Login



## Deliverables

**Deliverable 1.  Screenshot showing PuTTY or powershell SSH session from mgmt01 (use hostname, not ip address).  Elevate to root using sudo -i and within the session, ping champlain.edu. **

**Deliverable 2.  Confirm the Docker Service is running and provide a screenshot similar to the one below:**

**Deliverable 3.  Confirm that your sudo user can access and print out version information using a screenshot similar to the one below**

**Deliverable 4.  After running the docker hello world application as your named user & providing a screenshot similar to the one below, explain what has happened? **

**Deliverable 5.  Provide a screenshot similar to the one below that shows the docker-compose version.**

**Deliverable 6.  Provide a screenshot similar to the one below showing your "Hello Message":**

**Deliverable 7.  Provide a screenshot similar to the one below and an answer to the question:  Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?**

**Deliverable 8.  Research the docker run command.  What does the -d and -P mean?**

**Deliverable 9.  Screenshot showing a browsing session between mgmt01 and docker01 on the port shown in docker ps (you may have another port)**

**Deliverable 10.  Provide a screenshot showing a completed Wordpress installation that contains reference to the course and your name.  You should be accessing it by hostname and not IP address.**

## Troubleshooting

For some reason, when trying to access the cloud.cfg file inside /etc/cloud I didn't have sudoer privs. So I had to manually add it by `su champuser`-ing and nanoing into the /etc/sudoers config file. I did this by running the command `nano /etc/sudoers`. I wasn't able to get a screenshot but the error would pop up as:

So I used this [stackoverflow forum to help me](https://stackoverflow.com/questions/47806576/username-is-not-in-the-sudoers-file-this-incident-will-be-reported)

````
'kerry' is not in the sudoers file. This incident will be reported.
````

![image](https://github.com/user-attachments/assets/5cbb59d0-8fee-4b14-9909-6f3d95100d4a)

