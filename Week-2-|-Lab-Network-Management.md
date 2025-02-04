# Lab Network Management

### Setting up Web01-kerry

* IP address is `10.0.5.200/24`
* Gateway is `10.0.5.2`
* DNS Server is `10.0.5.5` 
* Search Domain is `kerry.local`
* Hostname is `web01-kerry`

![image](https://github.com/user-attachments/assets/19444f63-b877-4c6a-bf20-af76504ba8be)

* Make sure network adapter is on **LAN**

### Disable Root SSH:

*  Disable remote root ssh access within the PermitRootLogin no flag in /etc/ssh/sshd_config file.
*  Use the command nano /etc/ssh/sshd_config

![image](https://github.com/user-attachments/assets/f1a511cd-a312-49e1-82d6-df2a66f942b7)

Now start SSH:

![image](https://github.com/user-attachments/assets/d5f2aea4-4bd4-4c2c-850f-88c17d2248e1)

**Added to the DNS Server with both Forward and Reverse Lookup Zones:**

![image](https://github.com/user-attachments/assets/a22c51a8-5466-42b7-9af6-c927cd370f10)

![image](https://github.com/user-attachments/assets/c0145103-33d8-4b99-9eae-90ed84dfa842)

***
### Configuring fw01's SNMP Service

Figure out how to `enable` SNMP services on pfSense. Fill out the SNMP Daemon settings, and pay attention to the community string. Make sure to Bind SNMP to the LAN interface. Use your name for the System Contact.

* Go onto Wks01-kerry
* Go to fw01-kerry's pfsense through Google Chrome
* Login with username as Admin and my own password

Then follow the steps below:

![image](https://github.com/user-attachments/assets/4213a9b1-0966-4300-9960-39d3dc50b1f6)

![image](https://github.com/user-attachments/assets/0768d775-7486-49a4-83dc-ffb0ec542b3c)

![image](https://github.com/user-attachments/assets/f155a17c-3fff-4a3a-a6d3-a856d29b7401)

![image](https://github.com/user-attachments/assets/f5e761f1-5a07-4e14-ba45-dfa93775a573)

This is how you restart the SNMP service:

![image](https://github.com/user-attachments/assets/0d6174ba-1fec-4d4f-b009-040a640ca50c)
***
### Configuring Nmon01-kerry

![image](https://github.com/user-attachments/assets/49c339d1-8ab9-4c3b-84a0-7f8e65ddcef6)

* IP address: 10.0.5.11/24
* Gateway: 10.0.5.2
* DNS: 10.0.5.5
* Domain: kerry.local
* Hostname: nmon01-kerry
* Disable Root SSH by doing `nano /etc/ssh/sshd_config`
* Replacing `yes` with `no` on the `PermitRootLogin` line

**Add to DNS Server:**
* Both Forward and Reverse Lookup Zones

![image](https://github.com/user-attachments/assets/68880b99-8ee8-48ab-9b91-e306d2d1c060)

![image](https://github.com/user-attachments/assets/8c9b31a7-03d6-4afb-9335-817234e2c171)

**SSH from MGMT01-kerry**
* Disable IE Enhanced Security Configuration
* Note: PowerShell SSH is somewhat newer, and you may experience occasional keyboard issues. If this is the case, move to PuTTY. To pull down PuTTY from the internet, you will want to disable IE Enhanced Security Configuration on Server Manager.

![image](https://github.com/user-attachments/assets/ec5d6c9d-9437-4079-aaa8-e04b547e7339)

**Downloading PuTTY onto the Mgmt01-kerry VM**
* Microsoft Explorer is not shown on Desktop or Start Menu. I accessed it by going to a random file and clicking on it, and then opening it with Microsoft Explorer. Its weird that it doesn't show up, but this is a work around for it 💯 

![image](https://github.com/user-attachments/assets/b86c7454-f124-4324-a47c-9b97e023aed0)

![image](https://github.com/user-attachments/assets/fb6954d9-860b-4f0d-82df-71c1178d4da7)

**Using PuTTy to access Nmon01-kerry**

![image](https://github.com/user-attachments/assets/ddad84b6-2318-4f86-a077-b96946755163)
***
### Install and Test SNMP Client on Nmon01-kerry

![image](https://github.com/user-attachments/assets/5e3d2c4c-85aa-4643-9d28-a8be3733d544)

### Deliverable 1.  Take a screenshot of the output that shows some SNMP values from fw01 (note the nslookup to make sure of the hostname). 

![image](https://github.com/user-attachments/assets/4296b755-0290-4b8e-9bf6-fe5fd447cd4e)

***
### Install SNMPD (a SNMP Server) on Web01-kerry:

By now you should be remotely managing your Linux systems from MGMT01 via PuTTY or Powershell/SSH and a named sudo account.

Go to web01-kerry VIA PuTTy:

![image](https://github.com/user-attachments/assets/9f2c27c3-ca16-4f10-bd76-370143a5df3e)

![image](https://github.com/user-attachments/assets/0f4c1b6f-6269-4425-9be3-c41a11125a5e)

The default snmp configuration does not suit our purpose. Make a backup copy of /etc/snmp/snmpd.conf and create a new/blank version.
* Edit your new snmpd.conf to reflect the following contents (these should be the only four lines in the file)

**Make a copy of the file first**

![image](https://github.com/user-attachments/assets/85d5d4eb-3153-4029-a76c-488658c341c8)


* Copying contents of one file into another is shown here on [SuperUser](https://superuser.com/questions/548447/copying-from-one-file-to-another-using-nano-editor)
* This can be done easier with `sudo cp snmpd.conf snmpd_copy.conf` and then removing the previous `snmpd.conf` by doing `sudo rm snmpd.conf` and then remaking it by running `sudo nano snmpd.conf`. I will be doing this for future reference, but the link above contains commands for Nano I had no idea about.

Contents of new snmpd.conf:

![image](https://github.com/user-attachments/assets/5143e3e2-1c75-4f2c-823f-ce4dbcc431ce)

**Exit out of snmp and then enable and start the snmpd service**

![image](https://github.com/user-attachments/assets/7e8eeb25-5ccb-493a-a1a9-8974143d366c)

**Check the status of snmpd service to see if its active**

![image](https://github.com/user-attachments/assets/6d87df3d-4055-41a6-91e4-896400627080)

**allow port 161/udp or the snmp service through the firewall permanently**

![image](https://github.com/user-attachments/assets/5eab2a99-2a41-4065-b843-c90d2b9089e8)

![image](https://github.com/user-attachments/assets/cfc1a9d2-379f-47ba-a242-126e96e9c160)

**From Nmon01-kerry, query Web01-kerry**

![image](https://github.com/user-attachments/assets/d6210479-f8e8-49fd-a891-a2ee06cd28d0)

### Deliverable 2.  Provide the output from the following command run on nmon01.

![image](https://github.com/user-attachments/assets/1dbdf8ed-91af-409e-8924-399d8cc4a5f8)

![image](https://github.com/user-attachments/assets/4c1ee95b-0242-4b85-b014-35e3f7c50555)

![image](https://github.com/user-attachments/assets/fbcb0ebc-0ae6-4885-ac01-d4e044054946)
