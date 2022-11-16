## File Permissions

File permissions are a big part of security.

Passwd (command) has access to /etc/passwd

### C program to tell you what account is running what program


### Accessing Rocky

Accessing rocky was easy. I tested what accounts were on the system and which weren't. Eventually I figured out I had access via my cyber.local account and used that to sign on. 

### Finding files

find (the command is called find) is a great tool for finding things on a computer. 

> find / -perm /4000 #how to find suid programs on linux
> find / -perm /2000 # sgid programs


