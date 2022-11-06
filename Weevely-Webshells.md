## Webshells

### How to do

Currently working on it

1. Using your webshell (simple-backdoor.php is a good one), upload it to the webserver

> My first attempt will be to use scp to transfer simple-backdoor.php to the /var/www/html directory on 10.0.5.21 under an admin account and hope that it deploys it. 

> scp simple-backdoor.php peregrin.took@10.0.5.21:/var/www/html

UPDATE: This did not work as I do not have the sufficient privileges on the target box.

I will try the python3 server now because why not.

UPDATE: I did not end up using the python3 server, instead I ended up using my ssh access to access peregrin.took and move the desired files around where I wanted. Then I used wget to extract them from the webserver. I do not understand how to execute a web shell yet so this was my alternative. This worked. 

2. Using wget from hostbox, target the desired file 

> wget http://10.0.5.21/passwd (I moved the passwd file into /var/www/html to be able to do this)


## Weevely

### What is it?

Weevely is a stealth PHP web shell that simulate telnet-like connection. It is an essential tool for web application post exploitation, and can be used as stealth backdoor or as a web shell to manage legit web accounts, even free hosted ones.
