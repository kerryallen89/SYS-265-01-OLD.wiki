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

* Note: to change computer name follow these steps...

1. Open File Explorer and right click on "This PC"
2. Click "Properties" and then click on "Change Settings"
3. Click "Change" next to "To rename this computer..."
4. Then type: WKS01-kerry (different for everyone)
5. Check "firstname" to your real first name

### **Connecting to the network**

**How to input network information**

1. Go to Control Panel
2. Click on "Network & Internet"
3. Click on 'Network and Sharing Center"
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

![{9607C11B-D116-4171-8FA6-DC280C1D6A5D}](https://github.com/user-attachments/assets/e1c6d32d-18d6-42f1-ab60-6d06c2bb66c2)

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

**Troubleshooting:**

![image](https://github.com/user-attachments/assets/633f3f6e-9fdf-48eb-b9c2-f1b348b72ccb)

Inside the network adapter settings, I wasn't able to do configure the Ethernet0 network settings due to the index being invalid. To fix this, I had to find the **ACTUAL** net adapter index for Ethernet0. To do this, I had to go to PowerShell inside CMD and type in the command **Get-NetAdapter**.

![image](https://github.com/user-attachments/assets/12034edb-ac13-4d73-835a-b33ad6bb653c)

* The actual index for Ethernet0 was **5**











