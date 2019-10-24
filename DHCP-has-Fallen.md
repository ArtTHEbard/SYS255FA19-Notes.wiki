## **LAB**
* In this lab, I was tasked with replacing the DHCP server after it was taken offline.
* My first step was to install DHCP services on FS01 through AD01.
  * I temporally set a static IP for my workstation
* I installed RSAT DHCP tools on AD02 in order to control FS01 DHCP
* I configured the New DHCP server to act the same as my old DHCP server by rightclicking on FS01 and using the DHCP manager and Create new Scope Wizard.
  * IP range: 10.0.5.100-150
  * Lease time: 1 week
 