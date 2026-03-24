# Certificates & Certificate Authorities

### Objectives:
* Create Root + Sub CAs
* Create custom cert templates
* Deploy custom cert templates for auto enrollment via GPO

### Prepare

Certificate Authorities (CA) are paramount in creating the “web of trust” we use daily. In this exercise, as reviewed in class, you will create 2 CAs and deploy a custom certificate template for user auto enrollment via GPO.

Additionally, as we discussed in class in this and previous exercises, this exercise provides ~ 80% which requires you to provide the remaining portion. The referenced “Reliable Resources” are rather solid sources which provide in-depth technical detail. Industry relies heavily on in-depth technical resources like this, so I’m introducing this method of learning as yet another way of augmenting your professional technical learning.

## Installing a CA

Add AD CS role on ad01, selecting its role as a CA. Once installation is finished, select to Configure AD CS. 

Since we’re making an Enterprise CA, best make certain -adm account is in the Enterprise Admins group before proceeding. Select CA role. Select Enterprise CA setup type. Select Root CA, since it is the first CA. Create a new private key; SHA512 at 4096-bit key length is fairly strong. Specify a Common Name which identifies you. Specify 7 years for the validity period (lucky number and all). 

* ad01 needs root CA role
* mgmt01 > server manager > all servers > ad01 > add roles and features > server roles > AD CS role (first one) > role is CA

![{354D0410-474C-453C-8949-B1BADC2CBAE6}](https://github.com/user-attachments/assets/344f1b51-7d2c-477b-b1e3-a91d2c9ed3a4)

![{2FBD70DA-15FA-41E9-8C02-265A96BD3162}](https://github.com/user-attachments/assets/4acb647b-1ddd-42a4-aac8-c90260266123)

![{6F188EE2-67D5-4DF0-9929-ED525D4F0221}](https://github.com/user-attachments/assets/297ff2d4-fe19-4461-b025-948febb22c95)

* make sure named admin account is an Enterprise Admin
* Active Directory Users and Computers > Enterprise Admins > Properties > Members > Add > kerry.allen-adm
* Configure Active Directory Certificate Services on the destination server > authenticate as administrative user > configure Certification Authority role > setup as Enterprise CA > Specify Root CA > Create New Private Key > SHA512 4096 bits > can leave CA name as is > Validity Period 7 years

![{37098F2F-5C5C-4902-83E5-81518267FD2E}](https://github.com/user-attachments/assets/41f283bf-431d-4e69-bf6d-11cb5360f64d)

![{5D06EB2A-DF9D-421F-9FC7-3B6EDDB51D2C}](https://github.com/user-attachments/assets/02eb24f4-c034-4fe4-b48c-8b0168727808)

![{BB4516A6-FEA7-4FE0-AC04-AD76C2B370B2}](https://github.com/user-attachments/assets/7a66dd29-47fb-43bb-bf56-30408afe0ce8)


![{DAA43C27-1701-418D-B355-E1EB181305CD}](https://github.com/user-attachments/assets/360218c7-4d88-46ff-adfe-011f05497a7f)

![{D2EAA751-91FA-4FB0-9B54-B533078FC8CF}](https://github.com/user-attachments/assets/def06a44-bed3-4b5c-a9d5-e458187544d9)

![{A3744633-D3EE-4B95-81BF-7991759E18AD}](https://github.com/user-attachments/assets/b75df25f-3d2d-4cf4-ad58-76e694772968)

* mgmt01 needs ad cs tools feature
* server manager > all servers > mgmt01 > add roles and features > features > remote server admin tool > role admin tools > active directory certificate services tools

![{6C54193C-ED51-4149-B72C-A60707EB2DD3}](https://github.com/user-attachments/assets/e6ade1b9-0853-4cd9-b229-f820846b542b)

![{8B2A0D96-AA92-4F89-A72E-D7167802BCC6}](https://github.com/user-attachments/assets/27dd0821-0738-48c0-96c4-161b27a43d27)

![{5187831B-B7B4-4261-A5C0-E86634BB30EE}](https://github.com/user-attachments/assets/87542db8-cc90-4a90-8c30-d83b70b2cdd4)

### **Here is my Root CA's Certificate + Screenshot for Deliverable 1**

![{C8F462CC-554B-41F8-8781-647DA4C1E9B4}](https://github.com/user-attachments/assets/b70094d8-8684-4c98-a353-95ad8c6f5c7a)

* ado1 > certification authority > kerry-ad01-kerry-ca ? properties > certificate #0 > details > copy to file > DER encoded binary > name: ad01-kerry-cert
* new share for certs: File and Storage Services > Shares > start the New Share Wizard > SMB Share - Quick > Enter Name ("Certs")
* move cert from Windows/system32 to \mgmt01\certs

![{F3C5BE67-04B3-472B-BBE9-6A4251FCD989}](https://github.com/user-attachments/assets/89eddc46-2ab9-4bf9-a564-25d6f2fab3b9)

## Installing a Subordinate CA

On mgmt01, you are going to create a Subordinate CA (Sub-CA), which is lower in hierarchy than the Root CA. You’ll use the Sub-CA to actually issue certs; Root CAs are used to create Sub-CAs. The process starts off similarly by adding the AD CS role, selecting the CA & CA Web Enrollment services, and leaving the IIS role configs as default. Once the installation is complete, continue to Configure AD CS. 

This should also look familiar using the -adm account, selecting both the CA and CA Web Enrollment Role Services. Select Enterprise CA setup type, and here select Subordinate CA since it is not the first CA. Create a new private key w/ same crypto specs. There’s a new Cert Request window, since this is a Sub-CA, it is going to create a Cert Request to the Root CA which is the Sub-CA’s parent CA (here’s that “Web of Trust” being built).

**Instructions**

* mgmt01 > server manager > all servers > mgmt01 > add roles and features > server roles > AD CS role (first one) > roles are CA and CA Enrollment Web Service > leave IIS config as is\

![{AFCBCC42-969E-4BF2-AF93-29D25EF4188B}](https://github.com/user-attachments/assets/d226d36e-2c97-4f98-959d-7d82c1c358b9)

![{CFEFB306-4182-445F-8D54-E0A4DF3F3FE8}](https://github.com/user-attachments/assets/8d838a52-3798-4989-ac94-c2cee235afa4)

![{7EB16746-92C5-4A95-8870-F203E8A0F576}](https://github.com/user-attachments/assets/f97ee672-12ab-46ae-8528-e51bee00f285)

* Configure Active Directory Certificate Services on the destination server > CA and CA Enrollment Web Service (do one and then the other if there's an error) > Enterprise CA > Sub CA > Create New Key > SHA512 4096 bits > leave name as is > request cert from parent CA (ad01)

![{D09C0A8F-FA0C-4552-804A-7134571AA110}](https://github.com/user-attachments/assets/870a991d-b461-4fea-91e5-b6c886114887)

![{63689C82-A75A-487E-9A6A-EAE496A91123}](https://github.com/user-attachments/assets/f124442a-4e2e-45e0-9b82-1a214da6bfc5)

view that this certificate was issued by ad01 by viewing it under kerry-ad01-kerry-ca issued certs

### **Here is my Sub-CA's Certificate + Screenshot for Deliverable 2**

![{37B2C824-D96E-420A-9442-F626C3C10A46}](https://github.com/user-attachments/assets/ace90391-3405-4d44-97ed-664dfb8affc9)

## Configuring Certs

On the Sub-CA, you are going to create a custom cert from a cert template to set it up for auto enrollment. Opening its CA console, right-click Cert Templates to manage them. Yes … There are plenty of Cert Templates to choose from. 

Instead of modifying an existing Cert Temp, you are going to duplicate one. Duplicating the User Template, name the new template “Champ Lab User”, and edit to add the extension for Smart Card Logon. Since we do not have email in our infra, remove email references from “Champ Lab User”’s Subject Name. Before closing the Cert Template Console, modify the template’s Security to allow Authenticated Users Read + Enroll + Autoenroll permissions.

### Creating a custom cert from a cert template
* Navigate to kerry-mgmt01-kerry-ca (sub ca) > Certificate Templates > Manage > "User" Template > Duplicate Template
   * General tab > Name: Champ Lab User
   * Extensions tab > Edit > Add > Smart Card Logon

![{EC32A14B-28FD-472B-BD23-CEDF7535A2A9}](https://github.com/user-attachments/assets/65c0f37f-123f-40ab-b24f-72022dfd010c)

   * Subject Name tab > Remove "Include email name in subject name" and uncheck "email name"
   * Security tab > Authenticated users can read, enroll, and autoenroll

* back to kerry-mgmt01-kerry-ca > Certificate Templates > New > Certificate Template to Issue > Champ Lab User

![{63E1F968-40F9-42F4-9DC8-F369C4BDE805}](https://github.com/user-attachments/assets/82c44fe5-7e98-44fd-8a39-da5379caa2c9)

### Group Policy for Auto Enrollment

The most effective way for auto enrollment is using our good friend, Group Policy. Create a new Group Policy named “Champ Lab Users” at the Domain level (affecting everyone and everything w/in the Domain). Navigate to user > policies > windows settings > security settings > public key policies to enable client auto enrollment and selecting every setting.

Search & Open Group Policy Management Console > Forest: kerry.local > Domains > kerry.local > Create a GPO, and Link it Here > Name: Champ Lab Users

Click Champ Lab Users > Edit > User Configuration > Policies > Windows Settings > Security Settings > Public Key Policies > Certificate Services Client - Auto Enrollment > Select Enabled and All Boxes as shown below:

![{CB34EAD6-8FCB-4A91-91FC-38C28CC313AB}](https://github.com/user-attachments/assets/46c84fce-1fea-4a9a-8c60-56d765d02082)

And now, the moment of truth … logon wks01 and running Powershell as Admin, trigger AD GPO updates via “gpupdate /force”. 

First, display the results of the active group policies on wks to confirm the new GPO is applied. 

### **Here are the results for gpresult /r + Screenshot for Deliverable 3**

![{DC93B33A-FD05-4EE0-A235-778217E6EB16}](https://github.com/user-attachments/assets/fa7907d3-152b-452b-9e21-351cf1496e2c)

* Find the newly auto-enrolled cert by adding the Certificate Snap-in via Microsoft Management Console
   * Search "Run"
   * Enter "mmc"
   * File > Add/Remove Snap-ins
   * Choose Certificate Store > Current user
   * Expand the Certificates tree to view kerry-ad01-kerry-ca

### **Here is the custom cert template which includes Smart Card Logon that is issued to Domain User via GPO + Screenshot for Deliverable 4**

![{8E1FD75D-A22D-4875-BE66-51CB263318D7}](https://github.com/user-attachments/assets/12e2f921-e5dd-414a-89b8-6338b4f4231b)

## Installing Windows Admin Center

While we might love our Server Management Console, there’s another alternative tool allowing host management, although this one relies upon web services allowing for greater flexibility.

* visit: https://microsoft.com/en-us/evalcenter/download-windows-admin-center
* Express Setup, Generate a self signed cert, Disable automatic updates, Install
* visit: https://localhost/
   * login: KERRY\kerry.allen-adm, password
* Add > Servers > ad01-kerry
* Add > Windows PCs > wks01-kerry

![image](https://github.com/user-attachments/assets/c5b5774a-3e5f-4522-930a-6e82436ec531)

### Extensions
* Settings > Extensions > Active Directory > right click > Install
* Settings > Extensions > DNS > right click > Install
* Settings > Extensions > Installed Extensions > All Azure Extensions > right click > Uninstall
* Settings > Extensions Installed Extensions > All Cluster Extensions > right click > Uninstall


![image](https://github.com/user-attachments/assets/74345535-299b-4d7d-80de-43e5584c0e47)

### Troubleshooting

Noting too bad happened other, I had an issue with WAC taking forever to install with WinRM configuring to HTTPS. But with a quick reinstall it was fine after.

### Reflection:

Could've been a lot worse especially with my luck with Server Manager. Should've had this made up a while ago but took forever to finish this, so I apologize for how late this is.


