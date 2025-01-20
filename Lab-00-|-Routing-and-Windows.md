# Lab 00 - Routing and Windows

### **Setting up fw01-kerry**

**Virtual Network Config**

![{14007613-9DF2-40BE-8FF6-E18D07583BC0}](https://github.com/user-attachments/assets/de4bf517-1934-4c70-8f64-ddd0f4b9e34a)

Note: for changes to take effect, restart VM even before initial boot

**Initial Config**

![{3FD36E24-AE4D-4E32-B7BD-5F7D607920A9}](https://github.com/user-attachments/assets/c8ba9988-0a7e-4fa7-bb38-b28f461889b7)

This screenshot shows my IP configurations in addition to a successful ping to google.com in fw01-kerry

* WAN address is 10.0.17.100/24

* LAN address is 10.0.17.2/24

* IPv4 upstream gateway address is 10.0.17.2/24 for WAN

### **Setting up WKS01-kerry**

**Virtual Network Config**

![{B7562658-5EE5-4CED-9AD4-8F602866BFAA}](https://github.com/user-attachments/assets/27e24ccb-40fa-49d5-9ecd-f9400081a36b)

**Open Account System Settings**

* Press the Windows Key, then type in __lusrmgr.msc__

* Open the __users__ folder and add a new local user (-loc at the end)

![{DA2B8C65-5716-4408-B04D-F027079A451A}](https://github.com/user-attachments/assets/80544792-52cc-43ad-813b-74758ccbf3f8)

**Adding Account to local admin's group**

* Go to properties on new user

* under __Member Of__, add user to group shown below:

