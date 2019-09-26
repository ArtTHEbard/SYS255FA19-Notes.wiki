**Creating a Firewall**
* Workstations are on a private IP (10.0.0.0) and therefore cannot connect to the internet without the help of a gateway.  
* /24 = CIDR notation (Subnet mask); dictates how many bits of the host id are used for network id, limiting the amount of available IP addresses. 
* The firewall VM acts as a firewall, Gateway, and router.

**Configuring vSphere (Lab 1)**
* The goal of this lab was to establish a working network using a server VM and a Windows Workstation VM. Within the first Vm, which was running OpnSense, I configured the Vm to act as a firewall connected to a LAN (em1 10.0.5.2) and a WAN (em0 10.0.17.164). In the Workstation VM, I configured the network settings to connect to the same LAN as my Firewall Vm (static ip: 10.0.5.100, Default Gateway: 10.0.5.2, and DNS: 10.0.5.2).  Once I was able to establish a connection to the Firewall GUI through the workstation (10.0.5.2 in browser) (see Issues), I configured the firewall to allow traffic to transfer in between the LAN and the WAN that the firewall was connected to. I set up my local domain as samjohnson.local. Once these steps were complete, I was able to access the Internet through the WAN using the workstation (confirmed using tracert command in Powershell). 

**Issues**
* I had a major issue during this lab is regards to virtual cable management.  I had mixed my interfaces for the LAN and the WAN in the firewall configuration, and because of this, I was unable to connect to the firewall from the workstation. 

**Topics for further Research**

[Default Gateway](https://github.com/ArtTHEbard/SYS255FA19-Notes/wiki/Default-Gateway)

[OpnSense](https://github.com/ArtTHEbard/SYS255FA19-Notes/wiki/OpnSense)

[Tracert](https://github.com/ArtTHEbard/SYS255FA19-Notes/wiki/Tracert)