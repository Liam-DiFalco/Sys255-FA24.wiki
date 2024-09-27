### Linux File permissions

User create
```
useradd "username"
passwd "username"
```

Group Create
```
groupadd groupname
```

Add user to group
```
usermod -aG "groupname" "username"
```

Change file ownership
```
chown :"groupname" /your/directory/yourfile.txt
```

Change file permissions
```
chmod "PERMISSIONOCTAL" /your/directory/yourfile.txt
```

Octal Permissions?
```
Octal permissions specify the permissions for a file or directory. Each digit in the number represents a different set of permissions for three categories: Owner, group and others.

Eg:
* 640:
  * Owner: Read and Write
  * Group: Read
  * Others, No permission
* 660:
  * Owner: Read and Write
  * Group: Read and Write
  * Others, No permission
```

Modify Access Control
```
setfacl -m u:"username":rwx /your/directory/yourfile.txt
```

R, W and X?
```
R = Read
W = Write
X = Execute
```

