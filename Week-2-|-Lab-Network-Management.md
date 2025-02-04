# Lab Network Management

### Setting up Web01-kerry

* IP address is `10.0.5.200/24`
* Default Gateway is `10.0.5.2`
* DNS Server is `10.0.5.5` 
* Search Domain is `kerry.local`
* Hostname is `web01-kerry`

![image](https://github.com/user-attachments/assets/19444f63-b877-4c6a-bf20-af76504ba8be)

* Make sure network adapter is on **LAN**

### Disable Root SSH:

*  Disable remote root ssh access within the PermitRootLogin no flag in /etc/ssh/sshd_config file.
*  Use the command vi /etc/ssh/sshd_config

![image](https://github.com/user-attachments/assets/f1a511cd-a312-49e1-82d6-df2a66f942b7)

Now start SSH:

![image](https://github.com/user-attachments/assets/d5f2aea4-4bd4-4c2c-850f-88c17d2248e1)

**Added to the DNS Server with both Forward and Reverse Lookup Zones:**

![image](https://github.com/user-attachments/assets/a22c51a8-5466-42b7-9af6-c927cd370f10)

![image](https://github.com/user-attachments/assets/c0145103-33d8-4b99-9eae-90ed84dfa842)

***
### Configuring fw01's SNMP Service

Figure out how to `enable` SNMP services on pfSense. Fill out the SNMP Daemon settings, and pay attention to the community string. Make sure to Bind SNMP to the LAN interface. Use your name for the System Contact.

