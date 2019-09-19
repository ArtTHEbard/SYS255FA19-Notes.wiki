**Basic File Permissions**
*I first used the useradd command to create the Users: Alice, Fred, Bob. I used the groupadd -g 1010 marketing and groupadd -g 1011 management commands to create the management and marketing groups. I used the usermod command to modify the user files and add Bob and Fred to the marketing group, and Alice to the management group. I used the chown command (sudo chown groupname /home/filepath/) to give ownership to the two directories to the respective user groups, and assigned full access to the users within the groups. I used the same command, but with usernames, to assign individual permissions for the users.
**Linux Permissions**
*r-read
*w-write
*x-execute