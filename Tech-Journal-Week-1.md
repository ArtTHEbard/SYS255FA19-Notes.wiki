**Creating a Firewall**
* Workstations are on a private IP (10.0.0.0) and therefore cannot connect to the internet without the help of a gateway.  
* /24 = CIDR notation (Subnet mask); dictates how many bits of the host id are used for network id, limiting the amount of available IP addresses. 
* The firewall VM acts as a firewall, Gateway, and router.

**Configuring vSphere (Lab 1)**
* The goal of this lab was to establish a working network using a server VM and a Windows Workstation VM. Within the first Vm, which was running OpnSense, I configured the Vm to act as a firewall connected to a LAN (em1 10.0.5.2) and a WAN (em0 10.0.17.164). In the Workstation VM 
