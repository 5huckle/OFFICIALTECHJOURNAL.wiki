# Intro


💡Many systems administrator's only experience with SELinux involves the quickest way to disable it.  This lab will highlight some of the major features of SELinux.  Even though many of you have been victimized by SELinux in the past, disabling SELinux is not encouraged unless there is compelling reason.Note, this lab makes use of the "old school" raw audit log to debug SELinux.  You may use the techniques shown in the video (journalctl) if you'd like.

***

## Pre Requisites

* Ensure that httpd is running on one of your rocky servers (web01/02)
* Ensure that server has access to the Internet for updates etc.
* Create a custom index page with your name and SEC-440 lab info
* NOTE: you will need to use SSH later in lab and web01 and/or web02 may have google 2fa auth configured.  May need to disable temporarily (see /etc/pam.d/sshd and comment out line)

***

## SELinux

First, lets install packages

```
sudo yum install policycoreutils policycoreutils-python-utils selinux-policy selinux-policy-targeted libselinux-utils setroubleshoot-server setools setools-console mcstrans
```

Add the following users to your Rocky VM:
* regularuser
* switcheduser
* guestuser
* restrictedduser

***

augmenting ls -l with a Z shows selinux information.
sos.conf has a 
* selinux user of system_u
* a role of object_r and 
* a type of etc_t.  
* The remaining :s0 has to do with security levels when implementing a multi level secure system (MLS) which is beyond the scope of this lab.

home directories have a selinux 
* user of unconfined_u, 
* a role of object_r and
* a type of user_home_dir_t.

Type ls -lZ /home

![image](https://user-images.githubusercontent.com/71235453/235728555-569bfc9f-5236-46bc-82be-778ea447614f.png)

***
## Process Contexts

Process contexts are a bit different. 
* user and role SELinux attributes are the same.  
* httpd_t and ftpd_t are considered process domains and not types.  

Try ps -efZ to show the process contexts.

![image](https://user-images.githubusercontent.com/71235453/235728334-ed41ad2e-1a67-4be0-8453-449f72e14f06.png)

***

## Deliverables

### Deliverable 1 Screenshot of webpage from xubuntu box

![image](https://user-images.githubusercontent.com/71235453/235723781-b7766b63-9758-4de4-9a4f-68991487c084.png)

### Deliverable 2 process domain highlighted

![image](https://user-images.githubusercontent.com/71235453/235730391-712924e6-f701-4038-abbc-26c897e6f7dd.png)

### Deliverable 3 selinux type for /var/www/html/index.html

![image](https://user-images.githubusercontent.com/71235453/235731929-3d2e163d-01f6-446d-ab03-3c6c66c9cb67.png)

### Deliverable 4 screenshot redhat release from xubuntu box

![image](https://user-images.githubusercontent.com/71235453/235732521-3268ec90-d688-4b5f-bdbe-dfbc01e599be.png)

### Deliverable 5 

it changed users from unconfined_u to system_u, the copy operand may change the owner of a file

### Deliverable 6 

![image](https://user-images.githubusercontent.com/71235453/235734313-42fa06cb-3b21-47b6-b4ca-7f19bbad06a8.png)

There was no error while accessing this

* selinux type associated with moved file
  * 
![image](https://user-images.githubusercontent.com/71235453/235735593-ba3742a8-6a0a-4d88-bd3d-0527c39cbbec.png)


* what happens to selinux context when you move a file?
  * it changes the associated type

### Deliverable 7 examine /var/log/audit/audit.log

I can't really do deliverable 7 as I was always able to access the file, there were never any error logs or changes I needed to make to allow this. 

![image](https://user-images.githubusercontent.com/71235453/235734313-42fa06cb-3b21-47b6-b4ca-7f19bbad06a8.png)

### Deliverable 8 UserDirs

I used [this](https://www.tecmint.com/enable-apache-userdir-module-on-rhel-centos-fedora/) guide to do the configurations necessary for setup

![image](https://user-images.githubusercontent.com/71235453/235744746-2035c515-84c4-41a2-a567-1eb6c932f2e2.png)


### Deliverable 9 SSH from xubuntu - rocky over port 2222

I used [this](https://computingforgeeks.com/change-ssh-port-centos-rhel-fedora-with-selinux/) guide for setup. I had to change /etc/sshd/sshd_conf, use a oneliner for semanage, and open port 2222 on firewall-cmd

![image](https://user-images.githubusercontent.com/71235453/235746792-140bbc0a-c2fe-4a6a-93c8-8208ca10a9e9.png)

### Deliverable 10 selinux error for su 

![image](https://user-images.githubusercontent.com/71235453/235749130-656ca933-f08c-41dc-90ef-0dfe608a133d.png)

![image](https://user-images.githubusercontent.com/71235453/235752456-7b48a34b-8534-425a-998c-d8e24d62da33.png)

### Deliverable 11 find a log entry that selinux prevented a script

![image](https://user-images.githubusercontent.com/71235453/235754081-5099f348-aa4a-4735-968a-69b3d11740b7.png)

![image](https://user-images.githubusercontent.com/71235453/235754181-3e41b9db-60f2-40b6-9005-e61c478c9ede.png)

### Deliverable 12 PERM SUDOERS ERROR

![image](https://user-images.githubusercontent.com/71235453/235757453-c74317aa-a837-43d4-8ebc-7a447f197427.png)



