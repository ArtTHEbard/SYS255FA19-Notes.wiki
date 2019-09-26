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

### Tips
* Allow RFC 1918 on OpnSense
* DHCP and ADDS can be built in parallel
* In ALL cases, subnet is 255.255.255.0
* 10.0.5.x/24 for network
* systemctl restart service
* firewall-cmd permanent and reload
* Make sure vShphere cabling is correct
* Close all windows ip config windows for effects to take
* PTR records, refresh the page. 


