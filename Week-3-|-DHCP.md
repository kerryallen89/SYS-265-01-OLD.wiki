### Installing DHCP tools to Windows AD Core


**Go to Server Manager on Mgmt01-kerry**

![image](https://github.com/user-attachments/assets/5782c61a-562f-4bde-b296-34d97cc31a71)

**In Server Roles, add `DHCP Server`**

![image](https://github.com/user-attachments/assets/b70632ab-6056-4656-a965-d9252d35ee58)

![image](https://github.com/user-attachments/assets/26ecfabd-1feb-4540-ba0a-163aa5392493)

![image](https://github.com/user-attachments/assets/d43b915c-f14d-4145-935f-e217d34458c2)

**MAKE SURE IT'S YOUR ADMIN ACCOUNT (IE: KERRY\kerry.allen-adm)**

![image](https://github.com/user-attachments/assets/e75caedc-9789-4db8-85d9-e136c24bd8b6)

![image](https://github.com/user-attachments/assets/d442ce73-ab0c-4a29-b9b9-ded3ddf40035)

### Configuring DHCP Server + New Scope


![image](https://github.com/user-attachments/assets/4f4e636f-c068-4c40-9a0e-92976f7190fa)

![image](https://github.com/user-attachments/assets/1de96965-6d82-49ca-9d41-7f3e1dd521c5)

![image](https://github.com/user-attachments/assets/78fbfd3f-7ad7-4b68-8416-fe101fa6419f)

* Start IP Address: 10.0.5.150
* End IP Address: 10.0.5.175
* Length: 24
* Subnet Mask: 255.255.255.0

![image](https://github.com/user-attachments/assets/7104b204-9384-4f72-948a-0dab771a0ce9)

Note: Leave the **Add Exclusions and Delay** Page blank. If we had devices that need __specific__ IPs to function, they would go here.

![image](https://github.com/user-attachments/assets/d9078036-35dd-4dca-90cf-486417d9eb0b)

We can leave the **Lease Duration** the same, no need for a change 💯 

![image](https://github.com/user-attachments/assets/6ac495b4-9833-45d9-8e93-3e2590a2b442)

![image](https://github.com/user-attachments/assets/c30f1790-1d15-4538-9a94-a6a39fe36026)

On page labeled **Router (Default Gateway)** add the IP Address:
* 10.0.5.2
* Then click **Add**

After this step, just complete the Wizard with all the default options it throws up :)

### Configuring Wks01-kerry

**Steps to take beforehand:**
* Go to Ethernet IPv4 Settings
* Configure it to `Automatic` instead of `Manual`

![image](https://github.com/user-attachments/assets/04008f20-09a4-4607-ae2c-9d381807cb48)

Open Command Prompt and Run:
* ipconfig /release
* ipconfig /renew
* ipconfig /all

![image](https://github.com/user-attachments/assets/f6a959ee-1c22-479c-bad0-e6ad04a88e07)

![image](https://github.com/user-attachments/assets/38eec477-d4df-4c22-8e65-359f6e0852ec)

![image](https://github.com/user-attachments/assets/f010e506-118b-43ef-a08e-cc7705b2ba70)

### Creating a PowerShell Script that locates the following info:
* Named Domain User: kerry.allen-adm
* IPv4 Address: 10.0.5.150
* DHCP Server IP: 10.0.5.5
* Gateway IP: 10.0.5.2
* DNS IP: 10.0.5.5

**The PowerShell Script Used:**

````
# Used to locate the Domain User and then assign it to a variable
$DomainUser = [System.Security.Principal.WindowsIdentity]::GetCurrent().name

# Get the IPv4 address of the current computer (ie. Wks01-kerry)
$IPv4Address = Get-NetIPAddress | Where-Object { $_.AddressFamily -eq "IPv4" -and $_.PrefixLength -eq 24 }

# Get the DHCP Server IP
$DHCPServerIP = Get-WmiObject -Class Win32_NetworkAdapterConfiguration | Where-Object { $_.DHCPEnabled -eq $true } | Select-Object -ExpandProperty DHCPServer

# Get the Gateway IP
$GatewayIP = (Get-NetIPConfiguration | Where-Object { $_.IPv4DefaultGateway } | ForEach-Object { $_.IPv4DefaultGateway | Select-Object -ExpandProperty NextHop })

# Get DNS Server Address
$DNSServer = Get-DnsClientServerAddress | Select-Object -ExpandProperty ServerAddresses

# Output the Network Information
Write-Host "Named Domain User: $DomainUser"
Write-Host "IPv4 Address: $($IPv4Address.IPAddress)"
Write-Host "DHCP Server IP: $DHCPServerIP"
Write-Host "Gateway IP: $GatewayIP"
Write-Host "DNS IP: $DNSServer"
````


### Deliverables:

***

**Deliverable 1: Log into wks01 as your named domain admin and configure the Network Adapter such that the IP address and DNS server are retrieved automatically from your new DHCP server.**

![image](https://github.com/user-attachments/assets/58f3d73f-2f0b-452b-b616-1dad967460d7)

**Deliverable 2: Create a focused Powershell script “dhcp_check.ps1” (with relevant comments) which provides at least the relevant data elements below:**

* Named Domain User
* IPv4 Address 
* DHCP Server's IP
* Gateway's IP
* DNS' IP

![image](https://github.com/user-attachments/assets/474c8584-6f91-4307-aeaf-b5094237d1bf)





