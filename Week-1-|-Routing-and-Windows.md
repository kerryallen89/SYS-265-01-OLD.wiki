# Lab 00 - Routing and Windows

### **Setting up fw01-kerry**

**Virtual Network Config**

![{14007613-9DF2-40BE-8FF6-E18D07583BC0}](https://github.com/user-attachments/assets/de4bf517-1934-4c70-8f64-ddd0f4b9e34a)

Note: for changes to take effect, restart VM even before initial boot

**Initial Config**

![{3FD36E24-AE4D-4E32-B7BD-5F7D607920A9}](https://github.com/user-attachments/assets/c8ba9988-0a7e-4fa7-bb38-b28f461889b7)

This screenshot shows my IP configurations in addition to a successful ping to google.com in fw01-kerry

* WAN address is 10.0.17.100/24

* LAN address is 10.0.5.2/24

* IPv4 upstream gateway address is 10.0.17.2/24 for WAN

### **Setting up wks01-kerry**

**Virtual Network Config**

![{B7562658-5EE5-4CED-9AD4-8F602866BFAA}](https://github.com/user-attachments/assets/27e24ccb-40fa-49d5-9ecd-f9400081a36b)

**Open Account System Settings**

* Press the Windows Key, then type in __lusrmgr.msc__

* Open the __users__ folder and add a new local user (-loc at the end)

![{DA2B8C65-5716-4408-B04D-F027079A451A}](https://github.com/user-attachments/assets/80544792-52cc-43ad-813b-74758ccbf3f8)

**Adding Account to local admin's group**

* Go to properties on new user

* under __Member Of__, add user to group shown below:

![{1E8D81E3-E5B5-4661-BF7E-675500EC81F4}](https://github.com/user-attachments/assets/7d990f75-8c4c-4871-b191-5063503b24d1)

* **DON'T FORGET TO PRESS APPLY!**

* Note: to change computer name, follow these steps...

1. Open File Explorer and right click on “This PC”
2. Click “Properties” and then click on “Change Settings”
3. Click "Change" next to "To rename this computer..."
4. Then type: WKS01-kerry (different for everyone)
5. Check "firstname" to your real first name

### **Connecting to the network**

**How to input network information**

1. Go to Control Panel
2. Click on "Network & Internet"
3. Click on "Network and Sharing Center"
4. Click on "Ethernet0" next to Connections
5. Click on Properties
6. Click on "Internet Protocol Version 4 (TCP/IPv4)

Settings should look like this:

![image](https://github.com/user-attachments/assets/b966fb1b-5a1a-41ca-80bc-698abc7b0001)

### **Configuring PfSense**

![{54A84AE4-E801-41C9-A2C0-0DBA47C331EE}](https://github.com/user-attachments/assets/02736d5e-e216-478c-a744-b04d52196a35)

* **hostname: fw01-yourfirstname**
* **domain: yourfirstname.local**
* **primary DNS server: 8.8.8.8**
* **uncheck block RFC1918 private networks (Step 4)**

**Proof of connection:**

![{7523BAD2-F092-434D-88E2-6D2EE4A85982}](https://github.com/user-attachments/assets/37f40845-88b6-4e76-be5a-2abfd27d9a20)

### **Setting up ad01-kerry: Server Core**

**Virtual Network Config**

![{1AC634DE-0295-49F5-9FE3-8EB82B3281FA}](https://github.com/user-attachments/assets/5613d82f-cdda-43ed-a0d0-fbd91f3a8d10)

**Initial Config**

![{7B073B00-0A52-4E08-8F89-258A4083AE72}](https://github.com/user-attachments/assets/561836a6-7889-48f6-874b-2270c2e32f9d)

* **IP: 10.0.5.5**
* **Netmask: 255.255.255.0**
* **Gateway: 10.0.5.2**
* **Preferred DNS: 10.0.5.2**

![{6AE3B5D7-60CF-433F-AB4E-89E32CB0C44C}](https://github.com/user-attachments/assets/73c59d29-bb25-4026-8881-7f7947083b8b)

* **New Computer name: ad01-kerry**

**After restart, __sconfig__ should look like this:**

![image](https://github.com/user-attachments/assets/bf92919f-2423-4aa6-b9b0-071974d0a3d6)

### **Installing AD on Server Core**

![{71DFB7C0-06EA-4D1E-A2C2-30F904DA283A}](https://github.com/user-attachments/assets/208c8304-54c4-4f8d-9adc-f1fbf9d37930)

**Then install the Forest with the following command:**

![{2845B685-6BA8-4EEE-8729-832BCA11AAE1}](https://github.com/user-attachments/assets/dd5cddc7-e064-4a55-80c6-01471b73ed7f)

**After Reset**

![{ADEE0958-9957-4276-9EBD-A3BD6EC59213}](https://github.com/user-attachments/assets/47897ac0-0bc0-40f5-a4b4-49b6c16e9040)

### **Setting up mgmt01-kerry**

**Virtual Network Config**

![image](https://github.com/user-attachments/assets/5641f07a-a67c-4c01-aeac-f548e8534bf9)

**Initial Config**

![image](https://github.com/user-attachments/assets/4b7bf3a3-5b9b-4a61-8ce0-e9e3494434be)

To connect Mgmt01-kerry to my domain, you can go into CMD and type in the command **sconfig** to pull up the server configuration options:

![image](https://github.com/user-attachments/assets/5878feb1-a0db-4a04-bf96-eb95abcb0540)

Go into the settings to change the Domain to your domain which you configured on AD01, which for me is **kerry.local,** and then enter the password for that Administrator account. 

It will then show a successful switch to your local domain, after a force restart:

![image](https://github.com/user-attachments/assets/230177d5-5e42-4044-b8b9-733b9168d98a)

**Installing Features on Mgmt01-kerry:**

> Where I [referenced](https://learn.microsoft.com/en-us/troubleshoot/windows-server/system-management-components/remote-server-administration-tools) how to do it

* `control panel`
* `programs`
* `Turn windows features on or off`

![image](https://github.com/user-attachments/assets/dfe043c5-6e00-4e48-aee3-223336febf69)

* `server manager`
* `manage`
* `add roles and features`

![image](https://github.com/user-attachments/assets/08c94e76-8057-494c-9ac1-c4de73b9e6c6)

**ADD THESE FEATURES ONLY**

Should look like this when done 💯 

![image](https://github.com/user-attachments/assets/177c0741-828e-46a2-a6e2-948ed26e6198)

### Using Server Manager on Mgmt01, add Ad01 to the list of Managed Servers:

> How to do that is [here:](https://learn.microsoft.com/en-us/windows-server/administration/server-manager/add-servers-to-server-manager)

* `add server`

![image](https://github.com/user-attachments/assets/d304ec63-0ec2-49e2-9d2d-43b31b478761)

![image](https://github.com/user-attachments/assets/1a33b7d3-0c95-49a1-b32d-eb50ef7e58fd)

### Creating named users:

Using `Active Directory Users and Computers`, create the following named users:
* `kerry.allen` (normal user)
* `kerry.allen-adm` (named domain user)
* Add your `-adm` account to the Domain Admins group

`local user - kerry.allen`

![image](https://github.com/user-attachments/assets/c2315ecb-770f-4757-b556-a08e7baccc1d)

`domain admin - kerry.allen-adm`

![image](https://github.com/user-attachments/assets/e4d47b5a-60c9-4299-bbcb-34b70ab538b6)

Click `Check Names`, and then it will then ask you to enter your login:

![image](https://github.com/user-attachments/assets/450c192f-be77-42ff-b19e-7bcc2998481f)

![image](https://github.com/user-attachments/assets/3abd3118-b57c-4b86-bc4b-a28794ff8650)

![image](https://github.com/user-attachments/assets/a7ef5d1a-90e1-45e0-b86a-897f16508953)

### DNS + Reverse and PTR in MGMT01-kerry

`DNS`

Create a Reverse Lookup Zone for the 10.0.5 network

Create an A record and PTR record for wks01-kerry

* With 10.0.5.100

Create an A record and PTR record for fw01-kerry

* With 10.0.5.2

Manually add the PTR records for ad01 and mgmt01:

* This can be done by going into the Server Manager, and then going to `DNS` and then right-clicking on `AD01-kerry` and then clicking on `DNS Manager`.

**Create a Reverse Lookup Zone for the 10.0.5 network**

![image](https://github.com/user-attachments/assets/c9763f71-71d5-48c5-8b14-4f6f977cb252)

![image](https://github.com/user-attachments/assets/51b4fd92-bd8c-4b54-8748-9d1b387aa8d5)

![image](https://github.com/user-attachments/assets/ab4af308-7245-4c68-9231-cd959a13c88b)

![image](https://github.com/user-attachments/assets/9922e130-615a-4945-b54c-b1b61fe3c0be)

**Create an A or AAAA record for wks01-kerry**

![image](https://github.com/user-attachments/assets/65f0bd71-f4a2-4783-9bab-2719691ab637)

![image](https://github.com/user-attachments/assets/564bc109-1fb3-4caa-9160-2eca4ca515e4)

**Create an A or AAAA record for fw01-kerry**

IP Address is `10.0.5.2`

![image](https://github.com/user-attachments/assets/04226d93-9715-4cb3-9cd7-6ef4f2710499)

**Create an PTR record for ad01-kerry and mgmt01-kerry**

For Ad01-kerry:

* Hit OK

![image](https://github.com/user-attachments/assets/b658a567-624b-476c-a1ce-2eccf96ec9fb)

For Mgmt01-kerry:

* Hit Ok

![image](https://github.com/user-attachments/assets/0383770d-97f6-499a-a38f-e0c4322f1a4b)

**THE RESULTS AYYY! Refresh for records to show up!** 💯

![image](https://github.com/user-attachments/assets/fe026113-f005-430b-8c81-9afb33bb12a7)

**On mgmt01, logout and then re-login as your kerry.allen-adm@kerry.local account.**

* This is used to test if everything went well

![image](https://github.com/user-attachments/assets/93c865c1-e9d5-4a41-a909-465596324bf1)

### Joining WKS01-kerry to Domain

* Be in WKS01-kerry for it to work obv

![image](https://github.com/user-attachments/assets/a824b040-8495-44f7-b271-af6e5b183c18)

![image](https://github.com/user-attachments/assets/76725ef6-7020-4881-bb4a-91b51379cd26)

![image](https://github.com/user-attachments/assets/d932e9d1-8e2b-473c-a7c5-4ca72f619ece)

![image](https://github.com/user-attachments/assets/c4a4b37c-d571-4081-9faa-8eb438125aae)

![image](https://github.com/user-attachments/assets/dd890c32-2fbb-45d3-a7d5-f4253cd3e010)

![image](https://github.com/user-attachments/assets/cb7d57d1-7a94-4a61-afe7-1054484e79b1)

![image](https://github.com/user-attachments/assets/46173a6e-7b75-4e47-9518-fbd3f268c861)

**AND THEN IT WORKED! BOOM!💪 BOOM!💪 BOOM!💪 BOOM!💪 BOOM!💪**

![image](https://github.com/user-attachments/assets/e3a49c82-990a-4835-a021-24dd270d8108)
***

### Deliverables:

* I logged back into my KERRY\Administrator account for these deliverables

`Deliverable 1:  Invoke powershell on mgmt01 and query the active directory for your three Windows computers:`

![image](https://github.com/user-attachments/assets/52fc3f63-e3d0-47c1-80bb-d164a4833e88)

`Deliverable 2:  Enumerate your two named Domain Users (adjust filter for your name)`

![image](https://github.com/user-attachments/assets/0667f012-9ba9-41fd-a0b5-cbabdb0cf53e)

`Deliverable 3:  Print your DNS Server address and DNS A Records.`

![image](https://github.com/user-attachments/assets/236243db-d799-4c86-96de-98f4255b57de)

![image](https://github.com/user-attachments/assets/014bdb1f-4ec5-43d7-a092-6624ec408cd9)

`Deliverable 4:  Check the first 3 hops of your route.`

![image](https://github.com/user-attachments/assets/69e212fa-f3d7-4290-8500-eff2d9b39c0f)

`Deliverable 5:  Deliverable 3 asked for A records.  Figure out how to enumerate all the PTR records.`

![image](https://github.com/user-attachments/assets/e45c1b6f-95c6-410b-b0ea-afb94286753b)

### **New Term 🤔**

**Kerberos Authentication:** 
* Essentially, it's an authentication protocol which is used to verify the identity of a user or a host. According to Fortinet, Kerberos is "a system or router that provides a gateway between users and the internet." So Kerberos acts as a sudo firewall when it comes to preventing cyber threat actors from entering private networks. 

Source: https://www.fortinet.com/resources/cyberglossary/kerberos-authentication

***
### **Troubleshooting:**

![image](https://github.com/user-attachments/assets/633f3f6e-9fdf-48eb-b9c2-f1b348b72ccb)

Inside the network adapter settings, I wasn't able to do configure the Ethernet0 network settings due to the index being invalid. To fix this, I had to find the **ACTUAL** net adapter index for Ethernet0. To do this, I had to go to PowerShell inside CMD and type in the command **Get-NetAdapter**.

![image](https://github.com/user-attachments/assets/12034edb-ac13-4d73-835a-b33ad6bb653c)

* The actual index for Ethernet0 was **5**

**Adding AD01-kerry to Mgmt01-kerry's Server Manager:**

![image](https://github.com/user-attachments/assets/94e4489d-64c6-4093-8769-aff95db68790)

At first, I thought it was an issue with the DNS for AD01-kerry, but I was still getting the error.

![image](https://github.com/user-attachments/assets/e2a276e0-3644-4143-90f5-ae2351a0c241)

So I then decided to see if it was an account issue. So I all I did was right-click on AD01-kerry and click `Manage As...` and enter my Administrator credentials which are `KERRY\Administrator` 

![image](https://github.com/user-attachments/assets/6a9a4c4d-38c3-4632-8f75-9beadc338926)

**When joining WKS01-kerry to kerry.local**

I kept getting this error:

![image](https://github.com/user-attachments/assets/62d0d6d5-c4c6-4d9d-b967-888c1799d006)

To fix this I went to:
* Ethernet0 > Properties > IPv4 Version 4 (TCP/IP) Properties
* Changed the DNS server to 10.0.5.5
* Then it worked! 💯 











