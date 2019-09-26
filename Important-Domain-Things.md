Domain: samjohnson.local
Admin User : sam.johnson-adm
User: sam.johnson

LAN: 10.0.5.0
DC: 10.0.5.5
DHCP: 10.0.5.3
DNS: 10.0.5.2
WKST: DHCP
DNS: 10.0.5.2

Building Own:
* CentOS
* Windows server
* windows 10
* OpnSense
1. VM1: Firewall
  * Nic1 = Wan(Bridged)
  * Nic2 = LAN(Local)
2. VM2: Wks01
  * Nic1 = LAN on Local Vm Net
3. Vm3: windows server.
  * LAN
4. VM4: Cent(dhcp) 
  * LAN 


