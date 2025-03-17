## Objectives: 
* Setup GPO
* Deploy Application 

### Prepare an OU, user & workstation

Before we get into configuring a Group Policy Object (GPO) within Active Directory (AD), let’s set the AD stage to deploy a software package. Via AD Users & Computers, create a “Test OU”.

![image](https://github.com/user-attachments/assets/8265f53b-ef19-43a8-8e28-cfcc44fdeba1)

This is done by:
* Right-clicking on kerry.local
* Adding a new Organizational Unit

For some fun … use Powershell on AD01 via MGMT01 to figure out how to create another OU called “Software Deploy”, move WKS01 and your regular named account into it, and then delete the Test OU.

### Deliverable 1.  Screenshot showing only your Powershell commands & output on AD01 via MGMT01:

* Creating another OU called Software Deploy under your domain.local:
````
New-ADOrganizationalUnit -Name "Software Deploy"
````
* Moving WKS01 and your regular named account into it:
````
Move-ADObject -Identity "CN=wks01-kerry,CN=Computers,DC=kerry,DC=local" -TargetPath "OU=Software Deploy,DC=kerry,DC=local"

Move-ADObject -Identity "CN=kerry.allen,CN=Users,DC=kerry,DC=local" -TargetPath "OU=Software Deploy,DC=kerry,DC=local"
````
* Deleting the Test OU:
````
Get-ADOrganizationalUnit -Identity 'OU=Test OU,DC=kerry,DC=local' | Set-ADObject -ProtectedFromAccidentalDeletion:$false -PassThru | Remove-ADOrganizationalUnit -Confirm:$false
````

Your GUI Display should look like the screen below once done!

![image](https://github.com/user-attachments/assets/e002c93c-60e6-4256-a148-ec756a60d9ff)

## Deploying Software via GPO

One popular GPO feature is deploying software across an AD domain.

On MGMT01, download the current Putty x64-bit Windows Installer Package.

Next, create a Share on MGMT01 named ‘Software’ and place Putty’s .msi in it, so users and computers (via GPO) can access & install it shortly.

Creating OU Share:

![image](https://github.com/user-attachments/assets/13b34437-a436-47a1-bce3-3a8e9e1c1f3b)

![image](https://github.com/user-attachments/assets/538ed206-6078-47a5-8246-71a24cdc6197)

![image](https://github.com/user-attachments/assets/bac2ed64-371b-4289-b035-6a868fd4bf88)

![image](https://github.com/user-attachments/assets/836ac572-9749-4ca8-a1dd-63e9d13aa03e)

### Deliverable 2.  Screenshot showing WKS01 under regular named account, doing a quick test of the new Share on MGMT under your regular named account on WKS01 displaying regular account, hostname & share with Putty’s .msi in it, as below:

![image](https://github.com/user-attachments/assets/5ba88e0d-d559-4c46-82db-bf23d875cd4a)

* Go into file explorer on wks01-kerry and type in `\\mgmt01-kerry.kerry.local\Software` in the search bar

### Via Group Policy Management feature on MGMT

You may need to install this, create a new GPO named ‘Deploy SW’ within the Software Deploy OU.

**Adding the feature since it was not downloaded already**

![image](https://github.com/user-attachments/assets/c6de39ec-3e11-41df-9d11-7d4b20c0da4f)

**Found in tools → Group policy management**

![image](https://github.com/user-attachments/assets/d5420109-7e45-438a-9503-12296f5be8b3)

**Forest → kerry.local → Click on Software Deploy → Create a GPO on this domain**

![image](https://github.com/user-attachments/assets/3f1824b4-ffa0-45f7-88ed-7bab900a598a)

**Edit the new GPO by creating a new Software installation, and assign Putty’s .msi package to deploy.**

* Can be found by clicking edit on the newly created policy

![image](https://github.com/user-attachments/assets/cd48057a-c826-43c1-b901-1c79a946b7ed)

![image](https://github.com/user-attachments/assets/dd180938-67fa-4475-a633-5fdc6c38bde2)

**A completed assigned package should look like below. Then close the GPO Management Editor.**

![image](https://github.com/user-attachments/assets/7d06d34e-4672-448b-bf37-2c0e55ad3153)

**With the new GPO setting, run “gpupdate /force” on WKS01, and then allow the restart when prompted. As always, read the message MS provides to understand why.**

![image](https://github.com/user-attachments/assets/630ea556-acc6-4ddb-916b-4dc76f79cf0e)

**Log on WKS01 under your regular named account, and voila ... your new GPO installed Putty.**

![image](https://github.com/user-attachments/assets/6dc5d951-f334-45a2-ae36-9b585ebf9b0b)

### Deliverable 3: (PT. 1) One screenshot of Event Viewer using the GUI displaying the only single System information event log from the source Application Management Group Policy which validates “The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded” on WKS01.

**Event Viewer → Windows logs → System → Filter Current Log**

**In this filter:**
* Event level = Information
* Event Sources = Application Management Group Policy

![image](https://github.com/user-attachments/assets/474321a1-b1dc-4a11-bfaf-a46a87caa0f3)

![image](https://github.com/user-attachments/assets/fefb78e3-81ce-42ec-8386-e082457855c7)

### Deliverable 3: (PT. 2) One screenshot of Powershell displaying the only single System information event log from source Application Management Group Policy which validates “The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded” on WKS01. 

````
Get-EventLog -LogName System -InstanceId 308
````

![image](https://github.com/user-attachments/assets/e887b07c-5989-4cdd-b1b4-177b1267ceff)




