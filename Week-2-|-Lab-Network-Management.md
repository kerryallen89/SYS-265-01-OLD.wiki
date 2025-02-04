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

> 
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

> 
### Installing SNMP Services on Ad01-kerry

**Go to Server Manager on Mgmt01-kerry**

![image](https://github.com/user-attachments/assets/acd5493f-6e5d-4221-b0e9-399558edb903)

* **Make sure when installing the features, to have the server selection be `ad01-kerry.kerry.local` and nothing is changing other than one thing in features.**

![image](https://github.com/user-attachments/assets/6f2645fe-fb0c-4ef6-8c4e-bab225e2896e)

![image](https://github.com/user-attachments/assets/8ae8f4bd-a69b-4c0f-9e7e-392980901779)

![image](https://github.com/user-attachments/assets/f1e55d0a-4b7b-4096-b196-4ed25b1b0b39)

> 

### Installing SNMP Tools on Mgmt01-kerry

**Stay in Server Manager on Mgmt01-kerry**

![image](https://github.com/user-attachments/assets/9529f88e-da29-4862-9ace-1239cd548513)

* **Make sure when installing the features, to have the server selection be `mgmt01-kerry.kerry.local` and nothing is changing other than one thing in features.**

![image](https://github.com/user-attachments/assets/330941ac-aba6-4af1-a29e-623bd5bc1b3c)

![image](https://github.com/user-attachments/assets/fc10fdb6-572d-45c1-9346-922e7c032d7e)

* When replicating Lab, don't select `SMTP Server Tools` that was a misclick on my part but it shouldn't effect the process at hand 💯 

![image](https://github.com/user-attachments/assets/fd544bd2-292d-4d9b-a64a-98eb785f9105)

> 

### Enable Remote Management on Ad01-kerry

**Remote Computer Management does not work immediately for our remote AD01 Server due to firewall restrictions as seen in the error message.**

![image](https://github.com/user-attachments/assets/37d5bd7a-f9d3-414f-8860-0a5d41b8e4dd)

![image](https://github.com/user-attachments/assets/98e3c4df-1d83-49c3-9397-5716e5ab4310)

**We can fix this by invoking a remote PowerShell session with Ad01-kerry from Mgmt01-kerry. This is how it's done 💯**

**Change the firewall rules by enabling the "Remote Event Log Management" Firewall Group**

* To log into the admin user on Ad01-kerry, we must run PowerShell on a different user and then use the username `KERRY\Administrator` which is the mgmt01-kerry admin user
* Then log in as the admin user, we must run this command:

![image](https://github.com/user-attachments/assets/8dcfb0af-3788-4df8-9a95-7c03c858936c)

![image](https://github.com/user-attachments/assets/08c1796f-89e7-4513-8656-4a2b410f97f7)

**Now try entering Computer Management again**

![image](https://github.com/user-attachments/assets/6ad62e7f-c288-4222-b012-fcd2fd523676)

> 
### SNMP Service Security Properties on Ad01-kerry

![image](https://github.com/user-attachments/assets/e0aba146-da38-4bed-a732-edc32705c2ef)

**Edit `localhost` to `nmon01-kerry`**

![image](https://github.com/user-attachments/assets/9f9c14f7-4ae9-4738-a967-82231e051926)

**Then add `SYS265` as an Accepted Community Name**

![image](https://github.com/user-attachments/assets/e1a9f764-0d0d-4250-9248-4c005726bcdc)

**Then hit Apply and OK**

![image](https://github.com/user-attachments/assets/60a8edae-4800-47d6-9391-c745b7715109)

**Restart the service**

![image](https://github.com/user-attachments/assets/bcdc11f2-3567-4d41-845a-7adb052ca34a)

> 

### Query Ad01-kerry from Nmon01-kerry

**From nmon01, find out how much SNMP information is available. In this case, 11843 lines were returned from the SNMP query to ad01.**

![image](https://github.com/user-attachments/assets/7d5bc30f-7a6d-451b-b0ed-defebd0696dc)

* NOTE: its `-l` not `-1` and the bottom number isn't a part of the command, I kept getting tripped up

### Deliverable 3.  Provide the output of the SNMP system values on ad01 with the following command:

![image](https://github.com/user-attachments/assets/a9598bbd-5845-4779-8b3f-83355fc0300f)

> 

### Capturing SNMP packets Nmon01-kerry -> Web01-kerry

On web01, run [tcpdump](https://www.tcpdump.org/manpages/tcpdump.1.html) listening to your primary interface, port 161 (udp/tcp), capturing 10 packets and dumping the packets in [ASCII](https://en.wikipedia.org/wiki/ASCII) format.

![image](https://github.com/user-attachments/assets/1c1ff3b8-d99f-49cf-973a-26a2cd8597bd)

**Now we need to see if we have Tcpdump, if not we have to install it 💯 **

![image](https://github.com/user-attachments/assets/64af771f-eb75-4e72-ace8-e89c900bcd28)

![image](https://github.com/user-attachments/assets/0b4815c7-b4f5-42a2-95b1-e7021f457057)

**On Nmon01-kerry, run your previous system query again Web01-kerry**

![image](https://github.com/user-attachments/assets/7df35621-add0-4014-b2fe-1ee19588a171)

### Deliverable 4.  Provide a screenshot from the tcpdump session on web01 that shows the clear text community string.  Remember, anyone in a position to grab packets between nmon01 and the target can see this string.

![image](https://github.com/user-attachments/assets/dc2b317e-dc72-4322-ba5e-8267f5b92e77)

**How I got this to work:**
* Firstly, you have to have **BOTH** PuTTy Instances open (Web01-kerry and Nmon01-kerry)
* Then, run the command `sudo tcpdump -i ens192 port 161 -c10 -AAA` in the web01-kerry terminal
* After that, you run the command `snmpwalk -Os -c SYS265 -v2c Web01-kerry system` in the Nmon01-kerry PuTTy terminal

Would look something like this 💯 

![image](https://github.com/user-attachments/assets/b40aac71-1f54-40c6-9bcb-f43a83b9a057)
