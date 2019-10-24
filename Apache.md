## **Apache HTTPD & DHCP Re-hosting**
* Apache is on open source umbrella project with lots of features.
* HTTPS is the simple but important part.
* its free!
* Allows CA authentication of Linux machines through AD in our domain.
* Each Linux system has its own /etc/passwd and /etc/shadow
### **LAB**
* I first configured my web01 box (10.0.5.4) and added it to the domain.
* I downloaded apache (yum install httpd) and allowed the ports through my firewall (sudo firewall-cmd --permanent --add-port=80/tcp / sudo firewall-cmd --permanent --add-port=443/tcp)
* Next, I started apache using the systemctl command