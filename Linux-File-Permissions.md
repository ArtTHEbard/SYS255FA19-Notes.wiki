## **Basic File Permissions**
* Permissions are: Read, Write, eXecute.
* Permissions are displayed using ls -l, and are formatted [owner permissions][group permissions][other users permissions]
* Permissions can be granted by setting the owner (chown 'user' /filepath), then using the command (chmod [u,g,o][+-]/filepath
* The command ls -ld will list the owners and permissions for the directory.
* The command ls -l will list the permissions for the contents of a directory. 

### **Permission Lab**
* I first used the useradd command to create the Users: Alice, Fred, Bob. 
* I used the groupadd -g 1010 marketing and groupadd -g 1011 management commands to create the management and marketing groups. 
* I used the usermod command to modify the user files and add Bob and Fred to the marketing group, and Alice to the management group. 
* I used the chown command (sudo chown groupname /home/filepath/) to give ownership to the two directories to the respective user groups, and assigned full access to the users within the groups. I used the same command, but with usernames, to assign individual permissions for the users.
