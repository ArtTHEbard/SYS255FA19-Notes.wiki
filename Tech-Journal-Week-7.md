## **Windows Server Core File Share**
* Windows Core Config (accessed using command sconfig)
  *username - Administrator
  *password - You know it
  *hostname = fs01-samjohnson
  * IP = 10.0.5.8
  * gateway = 10.0.5.2
  * dns = 10.0.5.6
* After I added the Windows Core server to my domain, I installed RSAT File server tools and File Server Resource Management Tools to AD02. I added fs01 to my server list and added File server features to fs01 (File Server, File server resource Manager)
* I opened the firewall for the new share by using this command = netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes
* I created a new share on Ad02 by selecting the File Server option and going to the shares tab.
* Share file path: Local = C:\Shares\Sales Remote = \\FS01-samjohnson\Sales
* Configured Permissions in the Share Setup Wizard.

### **File share GPO**
* User Policy > Preferences > Map Drive
* S Drive
* Targeted Deployment for the Sales-Users Groups
