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
chmod OCTALPERMISSION /your/directory/yourfile.txt
```