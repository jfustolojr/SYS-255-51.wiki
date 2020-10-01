## Common commands:
### groupadd 
Create new group
### usermod -aG "group" "user"
Adds "user" to "group"
### chgrp "group" "file"
Change "group" that has access to "file"
### chmod xxx "file/directory"
Changes permissions of "file" or "directory." xxx represents three-digit number (owner perms, group perms, other perms).

Number provided is based off binary: 100 - read, 010 - write, 001 - execute. Add together and convert to decimal to determine multiple perms.
### chmod u(+/-)(rwx) g(+/-)(rwx) o(+/-)(rwx) "file/directory"
Different method of changing permissions. Uses key-values instead of decimal number. 

u=user, g=group, o=other. r=read, w=write, x=execute. +=add permission, -=remove permission.