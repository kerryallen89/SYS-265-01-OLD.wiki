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


