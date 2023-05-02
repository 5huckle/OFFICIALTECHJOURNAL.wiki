# Intro

Find (or write) a tiered Web Application that makes use of a remote relational database (Wordpress, Django, wiki.js or similar).  Your job is to make your application's presentation and business/logic redundant.  You have been provided three new Ubuntu Server Virtual machines with which to make this happen (hooray for netplan).  Here's two sample demos.

* [Application Redundancy Part 1 - DB Redundancy](https://drive.google.com/file/d/1CE04rTDEcCaOQsQsvry57wC0XJi4dOTY/view?usp=sharing)
* [Application Redundancy Part 2 - Application Redundancy](https://drive.google.com/file/d/12dEhwoVG6y9zPxRXmZ4Kw0A4y__Ckot7/view?usp=sharing)


## Steps

1. Set up networking on u1, u2, u3 using netplan
2. 


### Networking

Use netplan to assign U1,2,3 addresses of 10.0.5.201,202,203 respectively


### MariaDB

```
sudo apt-get update
sudo apt-get install mariadb-server -y
sudo systemctl start mariadb
sudo systemctl status mariadb
sudo mysql_secure_installation

Enter current password for root (enter for none):
Switch to unix_socket authentication [Y/n] n
Change the root password? [Y/n] Y
New password:
Re-enter new password:
Remove anonymous users? [Y/n] Y
Disallow root login remotely? [Y/n] Y
Remove test database and access to it? [Y/n] Y
Reload privilege tables now? [Y/n] Y
```